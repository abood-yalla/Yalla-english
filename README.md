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
- Never change the Firestore document shape: name, pin, av, xp, streak, last, lessons, mistakes, badges, bank, rev, best, rates (only add fields, never remove).
- Keep replies and UI in simple Arabic. Do not use the ElevenLabs connector unless the owner says OK.

## To continue in a new chat
Clone this repo, open `index.html`, and continue from the "Planned" list below.

## Ideas
All ideas live in IDEAS.md. Add every new idea there immediately.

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

## Features built so far (2026-12-09)
- Two fixed YouTube videos per lesson (VID and VID2 maps in index.html); hotel video is the second link of the airport lesson.
- Lessons 2-4 are greetings, days of the week, seasons and months; lesson 1 is the alphabet.
- Quick 5-question review before every lesson (mistakes, hard-rated lessons, bank, previous lesson, older lessons).
- Review sections R1-R3 mix words, phrases, sentence ordering, life situations (SIT list) and mistakes.
- 60-second time challenge with personal best (field best); badges grid at the top; A0-to-A1 progress line counted over 90 lessons.
- After each lesson: rating of difficulty, reasons (listening, dictation, many words, video) and length; saved in field rates and shown in the parent panel.
- Not built yet (ideas): leaderboard between the two kids, A1-to-A2 path with grammar and short stories.

## Base features (from the start, all in index.html)
- Works on phone, iPad and laptop; installable on the home screen.
- Login with name and 4-digit PIN; parent panel (add, delete, view progress, change code).
- Progress saved and synced across devices (Firestore), with a local fallback.
- 30 lessons in 3 stages of 10; every 10th is a review; stars (1-3) per lesson; points (XP), levels and daily streak.
- Each lesson: new words with sound, mandatory video step, ready phrases, then exercises (pick the picture, meaning, arrange letters, type the word).
- Word bank (add words and phrases), mistakes review button, badges, confetti and sounds, short tip per unit.
- Pronunciation check on a word (Chrome desktop and Android only).
