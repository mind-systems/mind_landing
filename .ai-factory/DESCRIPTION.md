# Project: Mind Landing Page

## Overview

Landing page for the Mind app — a mindfulness and guided breathing application available on iOS and Android. The landing page presents the app to prospective users, communicates its value proposition, and directs visitors to download the app.

## Core Features

- Hero section with app description and App Store / Google Play download links
- Feature highlights (guided breathing sessions, session history, offline-first)
- Visual design consistent with the Mind app aesthetic (dark theme, calm palette)
- Responsive layout for desktop and mobile
- No backend, no build step, no dependencies

## Tech Stack

- **Language:** HTML5 + CSS3 + Vanilla JavaScript
- **Build:** None — single or multi-file static site, served as-is
- **Deployment:** Static hosting (any CDN or web server)

## Architecture Notes

Single-file or flat multi-file structure. All HTML, CSS, and JS live directly in the repository root. No package manager, no bundler, no framework. The existing `index.html` contains a Snake game placeholder that will be replaced with real landing content when ready.

See `.ai-factory/ARCHITECTURE.md` for detailed architecture guidelines.
Pattern: Flat Static Site

## Non-Functional Requirements

- Must render correctly on mobile (iOS Safari, Android Chrome) and desktop
- Page load: no external JS/CSS dependencies that could block rendering
- Accessibility: semantic HTML, proper alt text on images
- The Snake game placeholder (`index.html`) can be kept or removed when real content is ready
