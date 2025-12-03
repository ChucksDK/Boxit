# Boxbollen Clone - Technical Specification

## Overview

A gamified fitness app that counts physical activity (punches on a ball) using the phone's microphone, with social features, leaderboards, live battles, and cash prize competitions.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   iOS App       │   Android App   │   TV Apps (AirPlay/Cast)    │
│   (Flutter)     │   (Flutter)     │   (Screen mirroring)        │
└────────┬────────┴────────┬────────┴──────────────┬──────────────┘
         │                 │                       │
         └─────────────────┼───────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                        API GATEWAY                               │
│                    (REST + WebSocket)                            │
└─────────────────────────────┬───────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Auth Service   │  │  Game Service   │  │  Social Service │
│  (Supabase)     │  │  (Node.js)      │  │  (Node.js)      │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   PostgreSQL    │     Redis       │   Object Storage (S3)       │
│   (Supabase)    │   (Real-time)   │   (Videos/Avatars)          │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

---

## 1. Mobile App (Flutter)

### 1.1 Project Setup

```yaml
# pubspec.yaml
name: boxball_app
description: Gamified fitness ball game

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  
  # Audio Processing
  audio_streamer: ^4.0.0          # Real-time audio stream access
  fft: ^2.0.0                      # Fast Fourier Transform for audio analysis
  
  # Backend & Auth
  supabase_flutter: ^2.0.0         # Backend as a service
  
  # State Management
  flutter_riverpod: ^2.4.0         # State management
  
  # Real-time Communication
  web_socket_channel: ^2.4.0       # WebSocket for live battles
  
  # UI & Animation
  lottie: ^2.7.0                   # Animations
  confetti_widget: ^0.0.1          # Celebration effects
  
  # Utilities
  camera: ^0.10.5                  # For streaming/recording
  qr_code_scanner: ^1.0.1          # License QR scanning
  shared_preferences: ^2.2.0       # Local storage
  permission_handler: ^11.0.0      # Microphone permissions
  screen_brightness: ^0.2.2        # Keep screen on during games
  wakelock: ^0.6.2                 # Prevent screen sleep
```

### 1.2 Core Audio Hit Detection Algorithm

This is the heart of the app - detecting punches via microphone:

```dart
// lib/services/hit_detector_service.dart

import 'dart:async';
import 'dart:typed_data';
import 'package:audio_streamer/audio_streamer.dart';

class HitDetectorService {
  final AudioStreamer _audioStreamer = AudioStreamer();
  
  // Configuration - tune these based on testing
  static const double HIT_THRESHOLD = 0.65;        // Amplitude threshold (0.0-1.0)
  static const int MIN_HIT_INTERVAL_MS = 80;       // Minimum ms between hits (prevents double-counting)
  static const int SAMPLE_RATE = 44100;            // Standard audio sample rate
  static const double HIGH_PASS_CUTOFF = 200.0;    // Filter out low rumble (Hz)
  static const double LOW_PASS_CUTOFF = 4000.0;    // Filter out high noise (Hz)
  
  int _hitCount = 0;
  DateTime? _lastHitTime;
  bool _isListening = false;
  
  final StreamController<int> _hitController = StreamController<int>.broadcast();
  final StreamController<double> _amplitudeController = StreamController<double>.broadcast();
  
  Stream<int> get hitStream => _hitController.stream;
  Stream<double> get amplitudeStream => _amplitudeController.stream;
  
  int get hitCount => _hitCount;

  Future<void> startListening() async {
    if (_isListening) return;
    
    _hitCount = 0;
    _lastHitTime = null;
    _isListening = true;
    
    _audioStreamer.start(
      _onAudioData,
      sampleRate: SAMPLE_RATE,
    );
  }

  void _onAudioData(List<double> samples) {
    if (!_isListening) return;
    
    // Apply bandpass filter to isolate punch sounds
    final filteredSamples = _applyBandpassFilter(samples);
    
    // Calculate RMS amplitude
    final amplitude = _calculateRMS(filteredSamples);
    _amplitudeController.add(amplitude);
    
    // Detect hit based on threshold
    if (amplitude > HIT_THRESHOLD) {
      final now = DateTime.now();
      
      // Debounce: ensure minimum interval between hits
      if (_lastHitTime == null || 
          now.difference(_lastHitTime!).inMilliseconds > MIN_HIT_INTERVAL_MS) {
        _hitCount++;
        _lastHitTime = now;
        _hitController.add(_hitCount);
      }
    }
  }

  List<double> _applyBandpassFilter(List<double> samples) {
    // Simple IIR bandpass filter implementation
    // For production, consider using a proper DSP library
    
    final filtered = List<double>.filled(samples.length, 0.0);
    
    // High-pass filter coefficients (removes low frequency rumble)
    final hpAlpha = 0.95; // Adjust based on cutoff frequency
    
    // Low-pass filter coefficients (removes high frequency noise)
    final lpAlpha = 0.3;  // Adjust based on cutoff frequency
    
    double hpPrev = 0;
    double lpPrev = 0;
    
    for (int i = 0; i < samples.length; i++) {
      // High-pass
      final hp = hpAlpha * (hpPrev + samples[i] - (i > 0 ? samples[i-1] : 0));
      hpPrev = hp;
      
      // Low-pass
      final lp = lpPrev + lpAlpha * (hp - lpPrev);
      lpPrev = lp;
      
      filtered[i] = lp;
    }
    
    return filtered;
  }

  double _calculateRMS(List<double> samples) {
    if (samples.isEmpty) return 0.0;
    
    double sumSquares = 0.0;
    for (final sample in samples) {
      sumSquares += sample * sample;
    }
    
    return sqrt(sumSquares / samples.length);
  }

  void stopListening() {
    _isListening = false;
    _audioStreamer.stop();
  }

  void reset() {
    _hitCount = 0;
    _lastHitTime = null;
    _hitController.add(0);
  }

  void dispose() {
    stopListening();
    _hitController.close();
    _amplitudeController.close();
  }
}
```

### 1.3 Advanced Hit Detection with ML (Optional Enhancement)

For better accuracy, train a simple classifier:

```dart
// lib/services/ml_hit_detector.dart

import 'package:tflite_flutter/tflite_flutter.dart';

class MLHitDetector {
  late Interpreter _interpreter;
  
  // Audio feature extraction settings
  static const int WINDOW_SIZE = 1024;
  static const int HOP_LENGTH = 512;
  static const int N_MFCC = 13;  // Mel-frequency cepstral coefficients
  
  Future<void> initialize() async {
    // Load TFLite model trained on punch sounds
    _interpreter = await Interpreter.fromAsset('assets/models/hit_classifier.tflite');
  }

  Future<bool> isPunchSound(List<double> audioWindow) async {
    // Extract MFCC features
    final features = _extractMFCC(audioWindow);
    
    // Run inference
    final output = List<double>.filled(1, 0);
    _interpreter.run(features, output);
    
    // Threshold for classification
    return output[0] > 0.7;
  }

  List<double> _extractMFCC(List<double> samples) {
    // Implement MFCC extraction
    // This is simplified - use a proper audio processing library
    // like 'flutter_audio_features' for production
    
    // 1. Apply Hamming window
    // 2. Compute FFT
    // 3. Apply Mel filterbank
    // 4. Take log
    // 5. Apply DCT
    
    return []; // Placeholder
  }

  void dispose() {
    _interpreter.close();
  }
}
```

### 1.4 Game Modes

```dart
// lib/models/game_mode.dart

enum GameModeType {
  timed5Seconds,
  timed10Seconds,
  timed30Seconds,
  countdown100,
  infinite,
  reaction,
  clapping,
}

class GameMode {
  final GameModeType type;
  final String name;
  final String description;
  final Duration? duration;
  final int? targetHits;
  final bool usesHitDetection;
  
  const GameMode({
    required this.type,
    required this.name,
    required this.description,
    this.duration,
    this.targetHits,
    this.usesHitDetection = true,
  });
  
  static const List<GameMode> allModes = [
    GameMode(
      type: GameModeType.timed5Seconds,
      name: '5 Second Challenge',
      description: 'How many hits in 5 seconds?',
      duration: Duration(seconds: 5),
    ),
    GameMode(
      type: GameModeType.timed10Seconds,
      name: '10 Second Challenge',
      description: 'How many hits in 10 seconds?',
      duration: Duration(seconds: 10),
    ),
    GameMode(
      type: GameModeType.countdown100,
      name: 'Race to 100',
      description: 'Reach 100 hits as fast as possible',
      targetHits: 100,
    ),
    GameMode(
      type: GameModeType.infinite,
      name: 'Infinite Mode',
      description: 'Keep going until you stop',
    ),
    GameMode(
      type: GameModeType.reaction,
      name: 'Reaction Test',
      description: 'Tap when the screen changes color',
      usesHitDetection: false,
    ),
    GameMode(
      type: GameModeType.clapping,
      name: 'Clap Counter',
      description: 'Count your claps',
    ),
  ];
}
```

### 1.5 Game Session Manager

```dart
// lib/services/game_session_service.dart

import 'dart:async';
import 'package:flutter_riverpod/flutter_riverpod.dart';

enum GameState { idle, countdown, playing, finished }

class GameSession {
  final GameMode mode;
  final DateTime startTime;
  int hitCount;
  Duration elapsed;
  GameState state;
  
  GameSession({
    required this.mode,
    required this.startTime,
    this.hitCount = 0,
    this.elapsed = Duration.zero,
    this.state = GameState.idle,
  });
}

class GameSessionNotifier extends StateNotifier<GameSession?> {
  final HitDetectorService _hitDetector;
  Timer? _gameTimer;
  Timer? _countdownTimer;
  StreamSubscription? _hitSubscription;
  
  GameSessionNotifier(this._hitDetector) : super(null);

  Future<void> startGame(GameMode mode) async {
    // 3-2-1 countdown
    state = GameSession(
      mode: mode,
      startTime: DateTime.now(),
      state: GameState.countdown,
    );
    
    int countdown = 3;
    _countdownTimer = Timer.periodic(Duration(seconds: 1), (timer) {
      countdown--;
      if (countdown <= 0) {
        timer.cancel();
        _beginGame();
      }
    });
  }

  void _beginGame() {
    final session = state!;
    state = GameSession(
      mode: session.mode,
      startTime: DateTime.now(),
      state: GameState.playing,
    );
    
    // Start listening for hits
    _hitDetector.startListening();
    _hitSubscription = _hitDetector.hitStream.listen((count) {
      if (state?.state == GameState.playing) {
        state = GameSession(
          mode: state!.mode,
          startTime: state!.startTime,
          hitCount: count,
          elapsed: DateTime.now().difference(state!.startTime),
          state: GameState.playing,
        );
        
        // Check for target-based completion
        if (state!.mode.targetHits != null && count >= state!.mode.targetHits!) {
          endGame();
        }
      }
    });
    
    // Start game timer
    if (session.mode.duration != null) {
      _gameTimer = Timer(session.mode.duration!, endGame);
    }
    
    // Update elapsed time every 100ms
    Timer.periodic(Duration(milliseconds: 100), (timer) {
      if (state?.state != GameState.playing) {
        timer.cancel();
        return;
      }
      state = GameSession(
        mode: state!.mode,
        startTime: state!.startTime,
        hitCount: state!.hitCount,
        elapsed: DateTime.now().difference(state!.startTime),
        state: GameState.playing,
      );
    });
  }

  void endGame() {
    _gameTimer?.cancel();
    _hitSubscription?.cancel();
    _hitDetector.stopListening();
    
    if (state != null) {
      state = GameSession(
        mode: state!.mode,
        startTime: state!.startTime,
        hitCount: state!.hitCount,
        elapsed: state!.elapsed,
        state: GameState.finished,
      );
    }
  }

  Future<void> submitScore() async {
    if (state?.state != GameState.finished) return;
    
    // Submit to leaderboard
    await _submitToLeaderboard(
      mode: state!.mode.type,
      score: state!.hitCount,
      duration: state!.elapsed,
    );
  }

  Future<void> _submitToLeaderboard({
    required GameModeType mode,
    required int score,
    required Duration duration,
  }) async {
    // Implementation in backend section
  }

  @override
  void dispose() {
    _gameTimer?.cancel();
    _countdownTimer?.cancel();
    _hitSubscription?.cancel();
    super.dispose();
  }
}
```

### 1.6 QR License Scanner

```dart
// lib/services/license_service.dart

import 'package:qr_code_scanner/qr_code_scanner.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

class LicenseService {
  final SupabaseClient _supabase;
  
  LicenseService(this._supabase);

  // QR code format: "BOXBALL-{license_key}-{checksum}"
  static const String QR_PREFIX = 'BOXBALL-';

  Future<LicenseResult> activateLicense(String qrData) async {
    // Validate QR format
    if (!qrData.startsWith(QR_PREFIX)) {
      return LicenseResult.invalid('Invalid QR code format');
    }
    
    final parts = qrData.split('-');
    if (parts.length != 3) {
      return LicenseResult.invalid('Invalid license format');
    }
    
    final licenseKey = parts[1];
    final checksum = parts[2];
    
    // Validate checksum
    if (!_validateChecksum(licenseKey, checksum)) {
      return LicenseResult.invalid('Invalid license checksum');
    }
    
    // Check with backend
    try {
      final response = await _supabase
          .from('licenses')
          .select()
          .eq('license_key', licenseKey)
          .single();
      
      if (response['activated_at'] != null) {
        // Check if activated by same user
        if (response['user_id'] == _supabase.auth.currentUser?.id) {
          return LicenseResult.alreadyOwned();
        }
        return LicenseResult.alreadyUsed();
      }
      
      // Activate license
      await _supabase
          .from('licenses')
          .update({
            'user_id': _supabase.auth.currentUser?.id,
            'activated_at': DateTime.now().toIso8601String(),
          })
          .eq('license_key', licenseKey);
      
      return LicenseResult.success();
      
    } catch (e) {
      return LicenseResult.error(e.toString());
    }
  }

  bool _validateChecksum(String licenseKey, String checksum) {
    // Simple checksum validation (use proper HMAC in production)
    final computed = licenseKey.codeUnits.reduce((a, b) => a + b) % 10000;
    return computed.toString().padLeft(4, '0') == checksum;
  }

  Future<bool> hasValidLicense() async {
    final userId = _supabase.auth.currentUser?.id;
    if (userId == null) return false;
    
    final response = await _supabase
        .from('licenses')
        .select()
        .eq('user_id', userId)
        .maybeSingle();
    
    return response != null;
  }
}

class LicenseResult {
  final bool success;
  final String? message;
  final LicenseStatus status;
  
  LicenseResult._(this.success, this.status, [this.message]);
  
  factory LicenseResult.success() => LicenseResult._(true, LicenseStatus.success);
  factory LicenseResult.invalid(String msg) => LicenseResult._(false, LicenseStatus.invalid, msg);
  factory LicenseResult.alreadyUsed() => LicenseResult._(false, LicenseStatus.alreadyUsed);
  factory LicenseResult.alreadyOwned() => LicenseResult._(true, LicenseStatus.alreadyOwned);
  factory LicenseResult.error(String msg) => LicenseResult._(false, LicenseStatus.error, msg);
}

enum LicenseStatus { success, invalid, alreadyUsed, alreadyOwned, error }
```

---

## 2. Backend (Supabase + Edge Functions)

### 2.1 Database Schema

```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Users table (extends Supabase auth.users)
CREATE TABLE public.profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    username VARCHAR(30) UNIQUE NOT NULL,
    display_name VARCHAR(50),
    avatar_url TEXT,
    country_code CHAR(2),
    total_hits BIGINT DEFAULT 0,
    games_played INTEGER DEFAULT 0,
    best_5s_score INTEGER DEFAULT 0,
    best_10s_score INTEGER DEFAULT 0,
    level INTEGER DEFAULT 1,
    xp INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Licenses table
CREATE TABLE public.licenses (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    license_key VARCHAR(20) UNIQUE NOT NULL,
    batch_id VARCHAR(50),  -- For tracking production batches
    user_id UUID REFERENCES public.profiles(id),
    activated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Game scores / leaderboard
CREATE TABLE public.game_scores (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES public.profiles(id),
    game_mode VARCHAR(30) NOT NULL,
    score INTEGER NOT NULL,
    duration_ms INTEGER,
    device_info JSONB,
    verified BOOLEAN DEFAULT FALSE,
    video_url TEXT,  -- Optional video proof for competitions
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create indexes for leaderboard queries
CREATE INDEX idx_scores_mode_score ON public.game_scores(game_mode, score DESC);
CREATE INDEX idx_scores_user ON public.game_scores(user_id);
CREATE INDEX idx_scores_created ON public.game_scores(created_at DESC);

-- Competitions
CREATE TABLE public.competitions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    game_mode VARCHAR(30) NOT NULL,
    prize_pool_cents INTEGER DEFAULT 0,
    entry_fee_cents INTEGER DEFAULT 0,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,
    max_participants INTEGER,
    rules JSONB,
    status VARCHAR(20) DEFAULT 'upcoming',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Competition entries
CREATE TABLE public.competition_entries (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    competition_id UUID REFERENCES public.competitions(id),
    user_id UUID REFERENCES public.profiles(id),
    best_score INTEGER DEFAULT 0,
    attempts INTEGER DEFAULT 0,
    rank INTEGER,
    prize_won_cents INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(competition_id, user_id)
);

-- Social: Following
CREATE TABLE public.follows (
    follower_id UUID REFERENCES public.profiles(id),
    following_id UUID REFERENCES public.profiles(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (follower_id, following_id)
);

-- Direct messages
CREATE TABLE public.messages (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    sender_id UUID REFERENCES public.profiles(id),
    recipient_id UUID REFERENCES public.profiles(id),
    content TEXT NOT NULL,
    read_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Live battles
CREATE TABLE public.live_battles (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    challenger_id UUID REFERENCES public.profiles(id),
    opponent_id UUID REFERENCES public.profiles(id),
    game_mode VARCHAR(30) NOT NULL,
    challenger_score INTEGER,
    opponent_score INTEGER,
    winner_id UUID REFERENCES public.profiles(id),
    status VARCHAR(20) DEFAULT 'pending',  -- pending, active, completed, cancelled
    started_at TIMESTAMPTZ,
    ended_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Challenges (async competitions between users)
CREATE TABLE public.challenges (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    creator_id UUID REFERENCES public.profiles(id),
    game_mode VARCHAR(30) NOT NULL,
    creator_score INTEGER,
    title VARCHAR(100),
    expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE public.challenge_attempts (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    challenge_id UUID REFERENCES public.challenges(id),
    user_id UUID REFERENCES public.profiles(id),
    score INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Row Level Security
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.licenses ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.game_scores ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.competitions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.competition_entries ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.follows ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.live_battles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.challenges ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.challenge_attempts ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Public profiles are viewable by everyone"
    ON public.profiles FOR SELECT USING (true);

CREATE POLICY "Users can update own profile"
    ON public.profiles FOR UPDATE USING (auth.uid() = id);

CREATE POLICY "Users can view own license"
    ON public.licenses FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can view all scores"
    ON public.game_scores FOR SELECT USING (true);

CREATE POLICY "Users can insert own scores"
    ON public.game_scores FOR INSERT WITH CHECK (auth.uid() = user_id);

-- More policies as needed...
```

### 2.2 Edge Functions

```typescript
// supabase/functions/submit-score/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

interface ScoreSubmission {
  gameMode: string;
  score: number;
  durationMs?: number;
  deviceInfo?: Record<string, unknown>;
}

serve(async (req) => {
  try {
    const supabaseClient = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? "",
      {
        global: {
          headers: { Authorization: req.headers.get("Authorization")! },
        },
      }
    );

    const { data: { user } } = await supabaseClient.auth.getUser();
    if (!user) {
      return new Response(JSON.stringify({ error: "Unauthorized" }), {
        status: 401,
      });
    }

    const submission: ScoreSubmission = await req.json();

    // Validate score (basic anti-cheat)
    if (!isValidScore(submission)) {
      return new Response(JSON.stringify({ error: "Invalid score" }), {
        status: 400,
      });
    }

    // Insert score
    const { data: score, error } = await supabaseClient
      .from("game_scores")
      .insert({
        user_id: user.id,
        game_mode: submission.gameMode,
        score: submission.score,
        duration_ms: submission.durationMs,
        device_info: submission.deviceInfo,
      })
      .select()
      .single();

    if (error) throw error;

    // Update user stats
    await updateUserStats(supabaseClient, user.id, submission);

    // Check if this is a new personal best
    const rank = await getScoreRank(supabaseClient, submission.gameMode, submission.score);

    return new Response(
      JSON.stringify({
        success: true,
        score,
        rank,
        isPersonalBest: await isPersonalBest(supabaseClient, user.id, submission),
      }),
      { headers: { "Content-Type": "application/json" } }
    );

  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 500,
    });
  }
});

function isValidScore(submission: ScoreSubmission): boolean {
  // Basic validation rules
  const maxScores: Record<string, number> = {
    'timed5Seconds': 50,   // ~10 hits per second max humanly possible
    'timed10Seconds': 100,
    'timed30Seconds': 300,
  };

  const maxAllowed = maxScores[submission.gameMode];
  if (maxAllowed && submission.score > maxAllowed) {
    return false;
  }

  // Check duration makes sense for timed modes
  if (submission.gameMode === 'timed5Seconds' && submission.durationMs) {
    if (submission.durationMs < 4900 || submission.durationMs > 5500) {
      return false;
    }
  }

  return true;
}

async function updateUserStats(client: any, userId: string, submission: ScoreSubmission) {
  // Get current stats
  const { data: profile } = await client
    .from("profiles")
    .select("total_hits, games_played, best_5s_score, best_10s_score, xp, level")
    .eq("id", userId)
    .single();

  const updates: Record<string, unknown> = {
    total_hits: (profile.total_hits || 0) + submission.score,
    games_played: (profile.games_played || 0) + 1,
    xp: (profile.xp || 0) + calculateXP(submission),
  };

  // Update best scores
  if (submission.gameMode === 'timed5Seconds' && submission.score > (profile.best_5s_score || 0)) {
    updates.best_5s_score = submission.score;
  }
  if (submission.gameMode === 'timed10Seconds' && submission.score > (profile.best_10s_score || 0)) {
    updates.best_10s_score = submission.score;
  }

  // Check for level up
  const newLevel = calculateLevel(updates.xp as number);
  if (newLevel > profile.level) {
    updates.level = newLevel;
  }

  await client.from("profiles").update(updates).eq("id", userId);
}

function calculateXP(submission: ScoreSubmission): number {
  // Base XP from score
  let xp = submission.score;
  
  // Bonus for game completion
  xp += 10;
  
  return xp;
}

function calculateLevel(xp: number): number {
  // Simple level curve: level = floor(sqrt(xp / 100))
  return Math.floor(Math.sqrt(xp / 100)) + 1;
}

async function getScoreRank(client: any, gameMode: string, score: number): Promise<number> {
  const { count } = await client
    .from("game_scores")
    .select("*", { count: "exact", head: true })
    .eq("game_mode", gameMode)
    .gt("score", score);

  return (count || 0) + 1;
}

async function isPersonalBest(client: any, userId: string, submission: ScoreSubmission): Promise<boolean> {
  const { data } = await client
    .from("game_scores")
    .select("score")
    .eq("user_id", userId)
    .eq("game_mode", submission.gameMode)
    .gt("score", submission.score)
    .limit(1);

  return !data || data.length === 0;
}
```

### 2.3 Real-time Live Battles (WebSocket)

```typescript
// supabase/functions/battle-server/index.ts

import { serve } from "https://deno.land/std@0.168.0/http/server.ts";

interface Battle {
  id: string;
  players: Map<string, WebSocket>;
  scores: Map<string, number>;
  gameMode: string;
  startTime?: number;
  endTime?: number;
  status: 'waiting' | 'countdown' | 'active' | 'finished';
}

const activeBattles = new Map<string, Battle>();

serve((req) => {
  const { socket, response } = Deno.upgradeWebSocket(req);
  
  let currentBattleId: string | null = null;
  let userId: string | null = null;

  socket.onopen = () => {
    console.log("Client connected");
  };

  socket.onmessage = async (event) => {
    const message = JSON.parse(event.data);
    
    switch (message.type) {
      case 'auth':
        userId = await authenticateUser(message.token);
        socket.send(JSON.stringify({ type: 'auth_result', success: !!userId }));
        break;
        
      case 'create_battle':
        if (!userId) return;
        const battle = createBattle(userId, message.gameMode, socket);
        currentBattleId = battle.id;
        socket.send(JSON.stringify({ 
          type: 'battle_created', 
          battleId: battle.id,
          gameMode: message.gameMode 
        }));
        break;
        
      case 'join_battle':
        if (!userId) return;
        const joinResult = joinBattle(message.battleId, userId, socket);
        currentBattleId = message.battleId;
        if (joinResult.success) {
          // Notify both players
          broadcastToBattle(message.battleId, {
            type: 'battle_ready',
            players: joinResult.players,
          });
          // Start countdown
          startBattleCountdown(message.battleId);
        }
        break;
        
      case 'hit':
        if (!currentBattleId || !userId) return;
        const hitBattle = activeBattles.get(currentBattleId);
        if (hitBattle?.status === 'active') {
          const currentScore = (hitBattle.scores.get(userId) || 0) + 1;
          hitBattle.scores.set(userId, currentScore);
          
          // Broadcast score update
          broadcastToBattle(currentBattleId, {
            type: 'score_update',
            userId,
            score: currentScore,
          });
        }
        break;
        
      case 'leave_battle':
        if (currentBattleId) {
          leaveBattle(currentBattleId, userId!);
          currentBattleId = null;
        }
        break;
    }
  };

  socket.onclose = () => {
    if (currentBattleId && userId) {
      leaveBattle(currentBattleId, userId);
    }
  };

  return response;
});

function createBattle(userId: string, gameMode: string, socket: WebSocket): Battle {
  const battle: Battle = {
    id: crypto.randomUUID(),
    players: new Map([[userId, socket]]),
    scores: new Map([[userId, 0]]),
    gameMode,
    status: 'waiting',
  };
  
  activeBattles.set(battle.id, battle);
  return battle;
}

function joinBattle(battleId: string, userId: string, socket: WebSocket): { success: boolean; players?: string[] } {
  const battle = activeBattles.get(battleId);
  if (!battle || battle.status !== 'waiting' || battle.players.size >= 2) {
    return { success: false };
  }
  
  battle.players.set(userId, socket);
  battle.scores.set(userId, 0);
  
  return { 
    success: true, 
    players: Array.from(battle.players.keys()) 
  };
}

function startBattleCountdown(battleId: string) {
  const battle = activeBattles.get(battleId);
  if (!battle) return;
  
  battle.status = 'countdown';
  
  let countdown = 3;
  const countdownInterval = setInterval(() => {
    broadcastToBattle(battleId, { type: 'countdown', value: countdown });
    countdown--;
    
    if (countdown < 0) {
      clearInterval(countdownInterval);
      startBattle(battleId);
    }
  }, 1000);
}

function startBattle(battleId: string) {
  const battle = activeBattles.get(battleId);
  if (!battle) return;
  
  battle.status = 'active';
  battle.startTime = Date.now();
  
  // Determine duration based on game mode
  const durations: Record<string, number> = {
    'timed5Seconds': 5000,
    'timed10Seconds': 10000,
  };
  
  const duration = durations[battle.gameMode] || 10000;
  battle.endTime = battle.startTime + duration;
  
  broadcastToBattle(battleId, { 
    type: 'battle_start',
    duration,
    startTime: battle.startTime,
  });
  
  // End battle after duration
  setTimeout(() => endBattle(battleId), duration);
}

function endBattle(battleId: string) {
  const battle = activeBattles.get(battleId);
  if (!battle) return;
  
  battle.status = 'finished';
  
  // Determine winner
  let winnerId: string | null = null;
  let highScore = -1;
  
  for (const [playerId, score] of battle.scores) {
    if (score > highScore) {
      highScore = score;
      winnerId = playerId;
    }
  }
  
  broadcastToBattle(battleId, {
    type: 'battle_end',
    scores: Object.fromEntries(battle.scores),
    winnerId,
  });
  
  // Clean up after a delay
  setTimeout(() => activeBattles.delete(battleId), 30000);
}

function broadcastToBattle(battleId: string, message: any) {
  const battle = activeBattles.get(battleId);
  if (!battle) return;
  
  const messageStr = JSON.stringify(message);
  for (const socket of battle.players.values()) {
    if (socket.readyState === WebSocket.OPEN) {
      socket.send(messageStr);
    }
  }
}

function leaveBattle(battleId: string, userId: string) {
  const battle = activeBattles.get(battleId);
  if (!battle) return;
  
  battle.players.delete(userId);
  
  if (battle.players.size === 0) {
    activeBattles.delete(battleId);
  } else {
    broadcastToBattle(battleId, {
      type: 'player_left',
      userId,
    });
  }
}

async function authenticateUser(token: string): Promise<string | null> {
  // Verify JWT token with Supabase
  // Return user ID if valid
  return null; // Implement actual auth
}
```

---

## 3. TV/Screen Mirroring Support

```dart
// lib/services/screen_cast_service.dart

import 'package:flutter/services.dart';

class ScreenCastService {
  static const platform = MethodChannel('com.boxball/screencast');
  
  // For AirPlay (iOS)
  Future<void> enableAirPlay() async {
    if (Platform.isIOS) {
      await platform.invokeMethod('enableAirPlay');
    }
  }
  
  // For Chromecast (Android)
  Future<List<CastDevice>> discoverDevices() async {
    if (Platform.isAndroid) {
      final devices = await platform.invokeMethod('discoverCastDevices');
      return (devices as List).map((d) => CastDevice.fromMap(d)).toList();
    }
    return [];
  }
  
  Future<void> castTo(CastDevice device) async {
    await platform.invokeMethod('castTo', {'deviceId': device.id});
  }
  
  Future<void> stopCasting() async {
    await platform.invokeMethod('stopCasting');
  }
}

class CastDevice {
  final String id;
  final String name;
  final String type; // 'chromecast', 'airplay'
  
  CastDevice({required this.id, required this.name, required this.type});
  
  factory CastDevice.fromMap(Map<String, dynamic> map) {
    return CastDevice(
      id: map['id'],
      name: map['name'],
      type: map['type'],
    );
  }
}
```

---

## 4. UI Components (Key Screens)

### 4.1 Game Screen with Hit Counter

```dart
// lib/screens/game_screen.dart

import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class GameScreen extends ConsumerStatefulWidget {
  final GameMode mode;
  
  const GameScreen({required this.mode, super.key});
  
  @override
  ConsumerState<GameScreen> createState() => _GameScreenState();
}

class _GameScreenState extends ConsumerState<GameScreen> 
    with TickerProviderStateMixin {
  late AnimationController _pulseController;
  late AnimationController _countdownController;
  
  @override
  void initState() {
    super.initState();
    
    _pulseController = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 100),
    );
    
    _countdownController = AnimationController(
      vsync: this,
      duration: const Duration(seconds: 1),
    );
  }

  @override
  Widget build(BuildContext context) {
    final gameSession = ref.watch(gameSessionProvider);
    
    return Scaffold(
      backgroundColor: Colors.black,
      body: SafeArea(
        child: Stack(
          children: [
            // Background with amplitude visualization
            _buildAmplitudeVisualizer(),
            
            // Main content
            Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  // Countdown or timer
                  if (gameSession?.state == GameState.countdown)
                    _buildCountdown()
                  else if (gameSession?.state == GameState.playing)
                    _buildTimer(gameSession!),
                  
                  const SizedBox(height: 40),
                  
                  // Hit counter
                  _buildHitCounter(gameSession?.hitCount ?? 0),
                  
                  const SizedBox(height: 40),
                  
                  // Start button or status
                  if (gameSession == null || gameSession.state == GameState.idle)
                    _buildStartButton()
                  else if (gameSession.state == GameState.finished)
                    _buildResultsOverlay(gameSession),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildHitCounter(int count) {
    return AnimatedBuilder(
      animation: _pulseController,
      builder: (context, child) {
        return Transform.scale(
          scale: 1.0 + (_pulseController.value * 0.1),
          child: Container(
            padding: const EdgeInsets.all(40),
            decoration: BoxDecoration(
              shape: BoxShape.circle,
              gradient: RadialGradient(
                colors: [
                  Colors.red.shade400,
                  Colors.red.shade900,
                ],
              ),
              boxShadow: [
                BoxShadow(
                  color: Colors.red.withOpacity(0.5),
                  blurRadius: 30,
                  spreadRadius: 10,
                ),
              ],
            ),
            child: Text(
              count.toString(),
              style: const TextStyle(
                fontSize: 120,
                fontWeight: FontWeight.bold,
                color: Colors.white,
              ),
            ),
          ),
        );
      },
    );
  }

  Widget _buildAmplitudeVisualizer() {
    return StreamBuilder<double>(
      stream: ref.read(hitDetectorProvider).amplitudeStream,
      builder: (context, snapshot) {
        final amplitude = snapshot.data ?? 0.0;
        return CustomPaint(
          painter: AmplitudePainter(amplitude: amplitude),
          size: Size.infinite,
        );
      },
    );
  }

  Widget _buildTimer(GameSession session) {
    final remaining = session.mode.duration != null
        ? session.mode.duration! - session.elapsed
        : session.elapsed;
    
    return Text(
      _formatDuration(remaining),
      style: const TextStyle(
        fontSize: 48,
        color: Colors.white,
        fontWeight: FontWeight.w300,
      ),
    );
  }

  Widget _buildStartButton() {
    return ElevatedButton(
      onPressed: () {
        ref.read(gameSessionProvider.notifier).startGame(widget.mode);
      },
      style: ElevatedButton.styleFrom(
        backgroundColor: Colors.red,
        padding: const EdgeInsets.symmetric(horizontal: 60, vertical: 20),
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(30),
        ),
      ),
      child: const Text(
        'START',
        style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
      ),
    );
  }

  String _formatDuration(Duration duration) {
    final seconds = duration.inSeconds;
    final milliseconds = (duration.inMilliseconds % 1000) ~/ 10;
    return '$seconds.${milliseconds.toString().padLeft(2, '0')}';
  }
  
  @override
  void dispose() {
    _pulseController.dispose();
    _countdownController.dispose();
    super.dispose();
  }
}

class AmplitudePainter extends CustomPainter {
  final double amplitude;
  
  AmplitudePainter({required this.amplitude});
  
  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.red.withOpacity(amplitude * 0.3)
      ..style = PaintingStyle.fill;
    
    final center = Offset(size.width / 2, size.height / 2);
    final radius = (size.width / 2) * amplitude;
    
    canvas.drawCircle(center, radius, paint);
  }
  
  @override
  bool shouldRepaint(AmplitudePainter oldDelegate) {
    return oldDelegate.amplitude != amplitude;
  }
}
```

---

## 5. Folder Structure

```
boxball_app/
├── lib/
│   ├── main.dart
│   ├── app.dart
│   │
│   ├── config/
│   │   ├── supabase_config.dart
│   │   ├── theme.dart
│   │   └── constants.dart
│   │
│   ├── models/
│   │   ├── user_profile.dart
│   │   ├── game_mode.dart
│   │   ├── game_score.dart
│   │   ├── competition.dart
│   │   ├── battle.dart
│   │   └── license.dart
│   │
│   ├── services/
│   │   ├── hit_detector_service.dart
│   │   ├── game_session_service.dart
│   │   ├── license_service.dart
│   │   ├── auth_service.dart
│   │   ├── leaderboard_service.dart
│   │   ├── battle_service.dart
│   │   ├── competition_service.dart
│   │   ├── screen_cast_service.dart
│   │   └── notification_service.dart
│   │
│   ├── providers/
│   │   ├── auth_provider.dart
│   │   ├── game_provider.dart
│   │   ├── leaderboard_provider.dart
│   │   └── social_provider.dart
│   │
│   ├── screens/
│   │   ├── splash_screen.dart
│   │   ├── onboarding/
│   │   │   ├── welcome_screen.dart
│   │   │   ├── license_scan_screen.dart
│   │   │   └── profile_setup_screen.dart
│   │   ├── home/
│   │   │   └── home_screen.dart
│   │   ├── game/
│   │   │   ├── game_screen.dart
│   │   │   ├── game_modes_screen.dart
│   │   │   └── results_screen.dart
│   │   ├── leaderboard/
│   │   │   └── leaderboard_screen.dart
│   │   ├── competitions/
│   │   │   ├── competitions_list_screen.dart
│   │   │   └── competition_detail_screen.dart
│   │   ├── battles/
│   │   │   ├── battle_lobby_screen.dart
│   │   │   └── live_battle_screen.dart
│   │   ├── social/
│   │   │   ├── feed_screen.dart
│   │   │   ├── profile_screen.dart
│   │   │   ├── messages_screen.dart
│   │   │   └── stream_screen.dart
│   │   └── settings/
│   │       ├── settings_screen.dart
│   │       └── parental_controls_screen.dart
│   │
│   ├── widgets/
│   │   ├── hit_counter.dart
│   │   ├── amplitude_visualizer.dart
│   │   ├── countdown_timer.dart
│   │   ├── leaderboard_tile.dart
│   │   ├── user_avatar.dart
│   │   └── cast_button.dart
│   │
│   └── utils/
│       ├── audio_utils.dart
│       ├── validators.dart
│       └── formatters.dart
│
├── supabase/
│   ├── migrations/
│   │   └── 001_initial_schema.sql
│   └── functions/
│       ├── submit-score/
│       │   └── index.ts
│       ├── battle-server/
│       │   └── index.ts
│       └── generate-licenses/
│           └── index.ts
│
├── assets/
│   ├── images/
│   ├── animations/
│   └── models/
│       └── hit_classifier.tflite  (optional ML model)
│
├── android/
├── ios/
├── pubspec.yaml
└── README.md
```

---

## 6. Getting Started Commands

```bash
# Create Flutter project
flutter create boxball_app
cd boxball_app

# Add dependencies
flutter pub add audio_streamer fft supabase_flutter flutter_riverpod \
  web_socket_channel camera qr_code_scanner shared_preferences \
  permission_handler wakelock lottie confetti_widget

# Setup Supabase
npx supabase init
npx supabase start

# Run migrations
npx supabase db push

# Deploy edge functions
npx supabase functions deploy submit-score
npx supabase functions deploy battle-server

# Run the app
flutter run
```

---

## 7. Key Technical Decisions Summary

| Component | Technology | Rationale |
|-----------|------------|-----------|
| Mobile Framework | Flutter | Cross-platform, single codebase for iOS/Android |
| Hit Detection | Microphone + Audio Processing | No hardware needed in the ball, works with any ball |
| Backend | Supabase | Managed PostgreSQL, Auth, Realtime, Storage, Edge Functions |
| Real-time Battles | WebSocket (Supabase Realtime) | Low latency for live competitions |
| State Management | Riverpod | Type-safe, testable, scalable |
| Licensing | QR Codes + Database | Simple, no special hardware needed |
| Streaming | WebRTC (optional) | Industry standard for video |

---

## 8. Anti-Cheat Considerations

1. **Server-side validation**: All scores validated before leaderboard entry
2. **Time bounds checking**: Verify game duration matches mode
3. **Score rate limits**: Maximum humanly possible hits per second
4. **Device fingerprinting**: Track suspicious patterns
5. **Video verification**: For prize competitions, require video proof
6. **Audio analysis**: Optional ML to verify hit sounds are genuine

---

## 9. Monetization Points

1. **Physical product + license**: One license per ball purchased
2. **Competition entry fees**: Take percentage of prize pools
3. **Premium features**: Advanced stats, unlimited battles, ad-free
4. **Merchandise**: In-app store for branded gear