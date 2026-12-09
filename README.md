# Yalla English (منصة يلا إنجلش)

Arabic-only English learning platform for A0 learners (about 15 years old). Lessons 1-30 built so far (stages of 10, every 10th is a review). Plan: 90 lessons.

## How it works
- `index.html`: the whole app in one file (HTML, CSS, JS). No build step.
- `apple-touch-icon.png`: home screen icon (fox). Keep it next to `index.html`.
- Hosting: Netlify project `deft-taiyaki-744129`, linked to this repo (branch `main`). Every push to `main` is published automatically.
- Progress storage: Firebase Firestore, project `yalla-english-7a9e8`, collection `learners` (one document per learner). The web config is inside `index.html`.
- Login: type a name, then a 4-digit PIN. Parent panel is on the login screen.

## Rules for any future change
- Edit `index.html` only. Never rename it.
- Never change the Firestore document shape: name, pin, av, xp, streak, last, lessons, mistakes, badges, bank, rev.
- Keep replies and UI in simple Arabic. Do not use the ElevenLabs connector unless the owner says OK.

## To continue in a new chat
Clone this repo, open `index.html`, and continue from the "Planned" list below.

## Planned
- Lesson number at the top of each lesson.
- Pronunciation test (Chrome desktop and Android only).
- Lessons 31-90.

## Next session (agreed 2026-12-09)
- Remove the top-of-page line "أنهيت X من 90 درسا".
- End-of-lesson quiz (3 tap-to-reveal questions) is too long; user likes it but it duplicates the full test before it: remove or shorten.
- Check lesson 11 title "أجهز" (m2): wording may be wrong, suggest a better Arabic title.
- Collect Ali and Wateen feedback (lesson ratings are in the parent panel).
- Still open: delete the nameless fox user; kids log out/in; airport/hotel video review by Abdullah.
- Later: lesson number at top of lesson, pronunciation test, lessons 31-90, optional A1-to-A2 path.
