# HelloFinder.dk Postcard Marketing Landing Page

## Rules
1. First think through the problem, read the codebase for relevant files, and write a plan to tasks/todo.md.
2. The plan should have a list of todo items that you can check off as you complete them
3. Before you begin working, check in with me and I will verify the plan.
4. Then, begin working on the todo items, marking them as complete as you go.
5. Please every step of the way just give me a high level explanation of what changes you made
6. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
7. Finally, add a review section to the todo.md file with a summary of the changes you made and any other relevant information.
8. DO NOT BE LAZY. NEVER BE LAZY. IF THERE IS A BUG FIND THE ROOT CAUSE AND FIX IT. NO TEMPORARY FIXES. YOU ARE A SENIOR DEVELOPER. NEVER BE LAZY
9. MAKE ALL FIXES AND CODE CHANGES AS SIMPLE AS HUMANLY POSSIBLE. THEY SHOULD ONLY IMPACT NECESSARY CODE RELEVANT TO THE TASK AND NOTHING ELSE. IT SHOULD IMPACT AS LITTLE CODE AS POSSIBLE. YOUR GOAL IS TO NOT INTRODUCE NEW BUGS. IT'S ALL ABOUT SIMPLICITY
10. Never use em dash in text. 

## Project Overview
Landing page for HelloFinder.dk - a service that automatically sends personalized postcards to new homeowners on behalf of Danish tradespeople (håndværkere). The page targets service businesses like roofers, kitchen installers, electricians, etc.

## Tech Stack
- **Single-file HTML** with embedded CSS and JavaScript
- **No build tools** - just open `index.html` in a browser
- **Fonts**: Google Fonts (Fraunces + DM Sans)
- **Language**: Danish (da)

## Design System

### Colors
```css
--navy: #1a2b4a        /* Primary - trust, authority */
--navy-light: #243554
--navy-dark: #131f36
--amber: #e07a38       /* Accent - human touch, CTA */
--off-white: #f8f9fa   /* Background */
--warm-white: #fdfcfb
--sage: #7d9a8c        /* Secondary accent */
```

### Typography
- **Headlines**: Fraunces (serif) - craftsmanship, tradition
- **Body**: DM Sans (sans-serif) - modern, readable

### Animation Patterns
- Scroll-triggered fade-up with stagger delays
- Floating postcard illustrations in hero
- Intersection Observer for reveal animations

## File Structure
```
/
├── index.html     # Complete landing page (HTML + CSS + JS)
└── CLAUDE.md      # This file
```

## Sections
1. Hero - split layout with floating postcard animation
2. Problem - pain points for tradespeople
3. How It Works - 3-step process
4. Why Postcards - value proposition
5. No Risk - pricing/guarantee
6. Who It's For - service types grid
7. Different - competitive positioning
8. Social Proof - founder credibility
9. Final CTA - conversion
10. Footer

## Development
Run local server:
```bash
npx serve .
```
