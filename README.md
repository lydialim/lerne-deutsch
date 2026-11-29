# Lerne Deutsch

Free German practice workbooks by level: lessons with memory diagrams, a one-page cheat sheet and self-tests. Plain HTML, CSS and JavaScript: no build step, no backend.

## About this project

Lerne Deutsch was created as part of my own journey of learning German, together with Claude (an AI assistant). While preparing for the Goethe-Zertifikat A1, I wanted one place to put everything I was studying: short lessons, memory pictures for der/die/das, a one-page cheat sheet, flashcards and tests I could repeat until the words stuck. It grew from my own notes into a full workbook, and I'm sharing it for anyone else learning German.

- **Built for self-study:** lessons are bilingual (German first, English in brackets), and every German example can be read aloud with the 🔊 button.
- **Practice, not just reading:** tests come in rounds of 20 questions with stars, streaks and a daily goal, plus listening tests, a writing checker and speaking practice.
- **Private by design:** no accounts, cookies or tracking. Your progress and recordings stay in your own browser.
- **Made by a learner:** I'm not a teacher, and parts of the content were drafted with AI help, so mistakes are possible. Please check against your course or textbook. See the [disclaimer](DISCLAIMER.md).
- **Growing level by level:** A1 is done; A2 will follow as my own learning does.

Feedback and corrections are very welcome.

| Level | Start page | What's inside |
|---|---|---|
| A1 | [a1/](a1/index.html) | Deutsch A1 Trainer: 23 numbered lessons in 4 parts (grammar, letters and numbers, topics, A1 exam in Goethe format), a cheat sheet, 56 tests in rounds of 20 questions, with stars, streaks and a daily goal |
| A2 | coming later | |

Live site: https://lydialim.github.io/lerne-deutsch/

## Structure

```
lerne-deutsch/
├── README.md
├── CHANGELOG.md              what changed on the site, by date
├── index.html                landing page: choose a level
├── einrichtung.html          standalone voice and microphone setup page (detects the device, tests voice and mic); not part of any level menu
├── assets/                   shared by every level
│   ├── css/style.css         design system (colours: der blue, die red, das green, plural purple)
│   └── js/
│       ├── einrichtung.js    device detection and the voice / microphone tests (used by einrichtung.html)
│       ├── common.js         helpers + per-level browser storage
│       ├── layout.js         page header, phone bottom bar and lesson menu (reads window.LEVEL)
│       ├── quiz.js           test engine: overview tabs, 10-question rounds, progress, stars, review (reads TESTS, GROUPS, RULES)
│       └── speech.js         reads German aloud (🔊 buttons, listening tests, voice picker)
└── a1/
    ├── index.html            overview of all A1 lessons
    ├── grammatik.html        Teil A · lessons 1–7 (incl. mein/dein, mich/dich/ihn, du or Sie, war/hatte, Perfekt, modal verbs, separable and inseparable verbs, imperative, longer sentences)
    ├── zahlen.html           Teil B · lessons 8–9 (incl. time, prices, calendar)
    ├── themen.html           Teil C · lessons 10–22 (food and restaurant, family, flat, countries, weather, body and doctor, clothes, transport, hotel and post)
    ├── pruefung.html         Teil D · lesson 23 (the exam, listening and reading), writing checker, speaking practice, study tips
    ├── spickzettel.html      cheat sheet
    ├── entdecken.html         "Deutsch entdecken": interesting facts about the language, one topic at a time. Topic 1: how German assigns der / die / das (js/genus-data.js, js/genus.js). Topic 2: fun facts (countries, ß and umlauts, pronunciation, numbers, English cousins, loanwords, word order, history)
    ├── geschichten.html      nine longer stories and news reports with one illustration each (js/stories-data.js, js/stories-art.js, rendered by js/texte.js)
    ├── dialoge.html          five typical conversations with role-play mode (same renderer)
    ├── buchseiten.html       workbook pages: look up a page, jump to the matching lesson and test
    ├── karten.html           picture flashcards (emoji + article colour, guess der/die/das)
    ├── tests.html            all tests (open one directly: tests.html#artikel)
    └── js/
        ├── level.js          A1 menu, lesson list for the phone lesson menu (keep in step with the lessons) + storage prefix
        ├── data.js           shared word lists and helpers that lessons, exam and cards read (numbers, times, nouns, plurals)
        ├── texte-data.js     DIALOGS (markup {der:Wort} {v:Verb}); stories-data.js has STORIES, stories-art.js the SVG scenes; texte.js renders both
        ├── buchseiten-data.js workbook pages: one entry per page (page, class date, topic, grammar, links)
        ├── buchseiten.js     renders the workbook-page cards, newest class on top, search and page jump
        ├── data-tests.js     word lists and sentences used only by the tests (loaded on tests.html only)
        ├── karten-data.js    picture-card data (decks) and plural helpers, also used by the tests
        ├── daybar.js         24-hour "times of day" picture, drawn from DAYTIMES in data.js
        ├── tests.js          every test (TESTS), the tests-page tabs (GROUPS: [title, English, keys, tab label, tab English]) and the rule of the day (RULES)
        ├── karten.js         the picture-card screen (cards, study, guess der/die/das)
        ├── pruefung.js       writing checker and speaking practice (recordings stay in the browser)
        └── lessons.js        interactive parts of the lessons (clock, conjugation chips, word-order builder, floor plan / shop / family-tree scenes, weather / clothes / transport / hotel scenes, Sprechen simulator)
```

## Where to change things

- **Lesson text:** edit the page for that part (`a1/grammatik.html`, …). Each lesson is one `<section class="lesson" id="l-…">`.
- **Audio:** every `.train`, every element with `data-say="German text"`, and table columns headed Beispiel / Deutsch / Satz / Wort … get a 🔊 button automatically. See [Audio: setup and how it works](#audio-setup-and-how-it-works).
- **Workbook pages:** add an entry to `PAGES` in `a1/js/buchseiten-data.js` with the class date; the newest date shows on top as "Letzte Stunde".
- **Test questions:** add items to the lists in `a1/js/data-tests.js` (for example `WQ`, `ORDER`) or, for lists the lessons also read, `a1/js/data.js` (for example `NOUNS`).
- **A new test:** add an entry to `TESTS` in `a1/js/tests.js` and its key to `GROUPS` (same file). A question with `say: "…"` is read aloud (listening test). Link to it from a lesson with `<a class="go" href="tests.html#key">`.
- **Colours and fonts:** `assets/css/style.css`.

## Add a new level (for example A2)

1. Copy `a1/` to `a2/`.
2. In `a2/js/level.js`, change `id`, `level`, `title` and the menu.
3. Replace the lessons, `data.js`, `data-tests.js`, `karten-data.js` and `tests.js` with A2 content. `assets/` stays shared.
4. Add A2 to the table above and to the root `index.html`.

## Audio: setup and how it works

**How it works.** German is read aloud by the speech voice built into the browser or device (the Web Speech API). Nothing is downloaded from a server and no account is needed. The app lists the German voices it finds, ranking `de-DE` first and then Google, Natural, Premium or Enhanced voices, and uses the top one unless you choose another. The voice and the slow setting are saved in each visitor's browser. Recordings made on the exam page's Sprechen section stay in memory only: they are never uploaded and are lost on reload.

**iPhone (Safari or Chrome)**
1. Turn the volume up.
2. Settings → Accessibility → Spoken Content → Voices → Deutsch. Download a voice such as Anna or Markus; Enhanced or Premium voices sound more natural.
3. For recording, allow the microphone when asked. If you refused, go to Settings → Safari → Microphone, then reload.

**Computer (Chrome, Edge, Firefox or Safari)**
1. Windows: Settings → Time & language → Language & region → Deutsch → Language options → speech voice. Mac: System Settings → Accessibility → Spoken Content → System Voice → Manage Voices → Deutsch. Menu names differ between versions.
2. In the app, open **🔊 Stimme & Tempo** at the top of the page, choose a German voice and press **Test**.
3. For recording, allow the microphone. If you blocked it, click the padlock in the address bar, set Microphone to Allow, then reload.

**In the app**
- **🔊 Stimme & Tempo** (top of every page): voice choice, Test button and 🐢 langsam (slow, rate 0.65 instead of 0.9).
- Every 🔊 button reads its text aloud with the chosen voice.
- Sprechen (exam page): Anhören plays the model, Langsam plays it slower, Aufnehmen records up to 25 seconds, and Vergleichen plays the model followed by your recording.
- Recording needs a secure page (https, or localhost while developing). GitHub Pages is https.
- If no German voice is installed, the app shows a warning and the voice may sound English.

## Use it

- **Online:** GitHub Pages serves this repo at https://lydialim.github.io/lerne-deutsch/.
- **Locally:** open `index.html` in a browser.

Test scores are saved only in each visitor's own browser (localStorage).

## Licence and disclaimer

- Code and original content: [MIT License](LICENSE), © 2026 lydialim.
- Fonts in `assets/fonts/` keep their own SIL Open Font License (see the `OFL-*.txt` files there).
- This is an unofficial learner project, not affiliated with the Goethe-Institut or Klett, and it may contain mistakes. Read the full [DISCLAIMER](DISCLAIMER.md).
