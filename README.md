# AI Kahani — بچوں کے لیے اردو کہانیاں (Urdu Children's Story Generator)

A simple, mobile-friendly Urdu story generator for children. Pick a topic (جانور، دوستی، محنت، سچائی، مدد کرنا، صفائی) and an age group, and the app builds a brand-new story every time — with a moral (سبق), read-aloud in Urdu where the device supports it, and three comprehension questions for parents/teachers to ask afterwards.

> **Demo note:** یہ ڈیمو ہے۔ Stories are assembled by combining prepared Urdu sentences in different arrangements (template + combinatorial generation), so every generation differs — but this is not a substitute for a human-written story, and an adult reading along is always best. Read-aloud depends on the device having an Urdu text-to-speech voice; if none is found, the app says so plainly instead of pretending.

## Problem

Urdu storybooks for children are not always easy to find or afford, and the same few stories get repeated until children are bored. Parents who want a fresh, age-appropriate Urdu story with a good moral — at bedtime, in class, or on a phone — have few free options, and English story apps don't build Urdu reading habits.

AI Kahani solves this with:

- A new story on every tap — thousands of combinations per topic
- Age-appropriate length and language (3–5, 6–8, 9–12 years)
- A clear moral (کہانی کا سبق) in every story
- Read-aloud with sentence highlighting, so children can follow the words
- Comprehension questions to check understanding
- Full Urdu RTL interface, one screen, no sign-up, works offline

## Features

- **6 topics** — 🐰 جانور (animals), 🤝 دوستی (friendship), 💪 محنت (hard work), 🌟 سچائی (honesty), ❤️ مدد کرنا (helping others), 🧹 صفائی (cleanliness)
- **3 age groups** — ۳–۵ سال (short, simple, repetition-friendly), ۶–۸ سال (medium, with dialogue), ۹–۱۲ سال (longer, with reflection)
- **Combinatorial generation** — each topic has pools of heroes, places, problems, attempts, helpers, solutions and morals; one item is picked from each pool and woven into a story arc (opening → problem → attempt → help → solution → moral → closing), so stories rarely repeat
- **Story title & moral** — generated title, and the سبق highlighted in its own box
- **Read-aloud (کہانی سناؤ)** — uses the browser's `speechSynthesis`, automatically selecting an Urdu voice (`ur-*`) when available, speaking sentence by sentence at a child-friendly pace with the current sentence highlighted on screen; pause/resume and stop controls
- **Honest voice fallback** — if the device has no Urdu voice (or no speech support at all), the app shows a clear Urdu warning and suggests reading aloud together
- **3 comprehension questions** — about the main character, the problem, and the moral; answers hidden behind per-question and show-all toggles
- **New story button** — regenerate instantly with the same topic/age
- **Print** — print the story (with answers) for class or bedtime reading
- **Full Urdu RTL UI** — Nastaliq-friendly typography, large readable text
- **Mobile-responsive** — designed phone-first, works on desktop too

## How to Run

No build step, no server, no internet needed.

1. Download or clone this folder.
2. Open `index.html` in any modern browser (double-click the file, or open it via `file://`).
3. Choose a topic and age group, tap **✨ کہانی بناؤ**, then read it or tap **🔊 کہانی سناؤ**.

That's it. The whole app is a single self-contained HTML file with inline CSS and JavaScript and no external fonts, images, libraries or CDN links. For read-aloud, an Urdu voice must be installed on the device (many Android phones include one via Google Text-to-Speech; it can be added in device settings).

## Tech Stack

- **HTML5** — semantic, accessible markup, `lang="ur" dir="rtl"`
- **CSS3** — inline styles, CSS variables, responsive layout, print stylesheet
- **Vanilla JavaScript** — no frameworks; template + combinatorial story engine, Web Speech API (`speechSynthesis`) with Urdu-voice detection and sentence-by-sentence queueing/highlighting
- No dependencies, no build tools

## How Story Generation Works

1. **Pools** — every topic defines arrays of heroes (with short names), places, problems, failed attempts, helpers, solutions and morals, all in simple Urdu.
2. **Assembly** — one item is drawn at random from each pool and placed into a fixed story arc with varied openers, dialogues and closers; placeholders like `{hero}` and `{place}` are filled in. With 4–5 options per pool across 7+ pools, each topic yields thousands of distinct stories.
3. **Age shaping** — ages 3–5 get a short story with repetition ("کوشش کی، کوشش کی!"); ages 6–8 add dialogue and a helper scene; ages 9–12 add motivation, planning and a reflection paragraph.
4. **Questions** — generated from the actual story elements (hero, problem, moral), so they always match the story just told.

## Screenshots

<!-- Add screenshots here, e.g.: -->
<!-- ![Topic and age picker](screenshots/picker.png) -->
<!-- ![Generated story with moral](screenshots/story.png) -->
<!-- ![Comprehension questions](screenshots/questions.png) -->

_Screenshots to be added._

## Future Scope

- More topics: نماز و اخلاق، وقت کی پابندی، ماں باپ کی خدمت، علم کی اہمیت، ماحول کی حفاظت
- Illustrated scenes per topic (drawn, child-safe artwork)
- Roman Urdu / English translation toggle for bilingual reading
- Save favourite stories and a small personal library on the device
- Word-meaning helper: tap a difficult word to see its meaning
- Richer generation with branching choices ("اب گولو کیا کرے؟") so children steer the story
- Better Urdu voices as devices improve; recorded narration option

## Disclaimer

This is a demo. Stories are machine-assembled from prepared sentences and may occasionally read a little simply or repetitively — they are a reading aid, not literature. An adult should read along with young children. Read-aloud quality depends entirely on the device's Urdu voice.
