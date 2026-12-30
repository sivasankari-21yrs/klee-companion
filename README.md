# KLEE Companion — starter v0.1

This is an offline-first Progressive Web App (PWA) starter for personal KLEE preparation.

## Included
- Mobile-friendly dashboard
- Four subject areas
- Eight short starter lessons
- Twenty sample MCQs with explanations
- Local progress tracking
- Service worker cache for offline use after first online load

## Install on Android
A PWA must be served from HTTPS to install reliably. The files cannot be installed as a PWA by opening `index.html` directly.

Beginner-friendly route:
1. Create a GitHub account.
2. Create a new public repository named `klee-companion`.
3. Upload all files in this folder to the repository root.
4. In repository Settings → Pages, deploy from the `main` branch and `/ (root)`.
5. Open the resulting HTTPS Pages address in Chrome on your Android phone.
6. Use Chrome menu → Install app (or Add to Home screen).

After the first successful online visit, the app shell and included lessons/questions are cached for offline use. Open the app once while online before relying on offline access.

## Important
- Starter lessons and questions are illustrative practice content, not official KLEE material.
- Verify the target course, syllabus, pattern, dates and marking scheme against the relevant CEE Kerala prospectus.
- Progress is stored in local browser storage on one device; it is not synced or backed up.
- The Google Fonts import is optional; the app remains usable offline with system fonts if the font has not been cached.
