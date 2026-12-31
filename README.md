<div align="center">

# 👾 PIXEL WORD HUNTER

### // TOEIC EDITION //

**Learn business English like an arcade game.**

A neon pixel-art hunt with 600 TOEIC business-English vocabulary cards, adaptive spaced practice, typed recall, XP, pronunciation, optional cloud sync, and English / Русский / 한국어 interface localization.

[![Play](https://img.shields.io/badge/PLAY%20THE%20GAME-pixelwordhunter.pages.dev-ff2d78?style=for-the-badge)](https://pixelwordhunter.pages.dev)
[![PWA](https://img.shields.io/badge/INSTALLABLE-PWA-bf5fff?style=flat-square)](https://pixelwordhunter.pages.dev)
[![Languages](https://img.shields.io/badge/LANGUAGES-EN%20%7C%20RU%20%7C%20KO-00f5ff?style=flat-square)](#-languages-and-study-direction)
[![License](https://img.shields.io/badge/LICENSE-MIT-39ff14?style=flat-square)](#-license-attribution-and-trademarks)

*Краткий обзор на русском: [README.ru.md](README.ru.md) (полная документация — ниже на английском)*

</div>

---

## 🎮 What is Pixel Word Hunter?

**Pixel Word Hunter** is a retro arcade-style business-English vocabulary trainer for TOEIC study. Choose a category, answer short prompts, earn XP, identify difficult cards, and return when earlier cards are due for review.

The interface combines CRT scanlines, six neon and monochrome themes, pixel typography, synthesized sound effects, and a compact spaced-practice scheduler. There is no course setup and no account is required for local play.

**Press TRY or HUNT. Pick an answer. Build your vocabulary.**

### Three ways to play

| Mode | Bank | How it plays | XP per correct answer |
|---|---|---|---:|
| **Word Quiz** | 600 contextual cards in 50 categories | 10 prompts per round, four-choice or typed recall, adaptive spaced repetition, both question directions | 10 |
| **TOEIC TESTS** | 9 × 100 Part 5 incomplete sentences | A 100-question set with questions and options shuffled on every attempt, plus mistake review | 2 |
| **FULL TOEIC TESTS** | 12 tests × 194 questions, Parts 2–7 | Listening (browser speech) and reading with transcripts, visuals, explanations, and mistake review | 2 |

Part 1 is not implemented and the TOEIC banks are not official ETS material — the details and known limitations are documented in each mode's section below and in [`toeic_web_app/BANK_AUDIT.md`](toeic_web_app/BANK_AUDIT.md) and [`toeic_web_app/FULL_TESTS_AUDIT.md`](toeic_web_app/FULL_TESTS_AUDIT.md).

## ✨ The game at a glance

- **600 business-English vocabulary cards** across 50 TOEIC categories;
- **10-prompt standard hunts** selected from one category or the complete word bank;
- four-choice questions for new cards and most previously seen cards;
- a **25% typed-recall chance** for cards that have already been answered at least once;
- questions in both directions: English → translation and translation → English;
- the English term, active translation, and translated example shown after every answer;
- **10 XP** for each correct answer, plus score and accuracy summaries;
- per-card mastery, per-category progress bars, and a local daily streak;
- category search, focused **HARD WORDS** practice, and immediate mistake replay;
- a complete **WORD REVIEW** after continuing from every third round;
- tap-to-pronounce controls powered by the browser's speech engine;
- a separate **TOEIC TESTS** mode with 9 x 100 TOEIC Part 5 questions loaded lazily from `toeic_web_app/toeic_database.json`, with both the question order and the answer options shuffled on every attempt, plus mistake review and a MISTAKES set built from the questions missed so far;
- **FULL TOEIC TESTS** practice, with 12 source tests covering Parts 2–7, listening transcripts, visual context and mistake review;
- responsive play on phone, tablet, and desktop;
- installable PWA support and offline play after the first successful online load (the FULL TOEIC TESTS bank and graphics are cached the first time the mode is opened online).

Standard category and mixed hunts contain ten prompts. A hard-word round or a mistake-review round can contain fewer when fewer eligible cards are available.

## 🕹 How a hunt works

1. Open the game and press **TRY**, or **HUNT** when already authenticated.
2. Pick **Word Quiz** in the mode chooser that both buttons open.
3. Choose one of the 50 categories, or select **ALL** for a mixed hunt.
4. Answer ten prompts in a standard hunt. New cards begin with multiple choice; previously seen cards can switch to typed recall.
5. After each answer, review the English term, its active translation, and example sentences in both languages.
6. Earn **10 XP** for each correct answer.
7. At the end of the round, see correct answers, mistakes, accuracy, and XP earned.
8. Continue with the same hunt, replay only the mistakes, or exit to the menu.
9. Continuing after every third completed round opens a recap of all cards answered during those rounds.

The **TRY** button starts an anonymous Firebase sign-in in the background and opens guest play on the mode chooser. If Firebase is unavailable, the game continues with local browser storage. Email registration is optional and is only needed for cross-device synchronization.

### TOEIC TESTS mode

After HUNT/TRY the mode chooser offers a second drill: **900 TOEIC Part 5
incomplete sentences** in nine practice sets of 100, served from
`toeic_web_app/toeic_database.json`. Every attempt draws the questions in a
random order and shuffles the four options, so an answer is never remembered by
its position. Correct answers are worth 2 XP; the result screen shows correct,
wrong, accuracy, and XP earned, with retry and "choose another set" actions.

**Mistake review.** Wrong answers are remembered (per question, in local
storage), the result screen lists every missed item with the answer that was
given and the correct one, and a **REPEAT MISTAKES ONLY (N)** button reruns just
those items. The test list also grows a **MISTAKES** set with everything missed
so far, so a later session starts from what needs work. Answering an item
correctly removes it from the pool; when the pool is empty the extra set
disappears.

The sets are labelled "Part 5 · Set 1-9" on purpose: the bank trains the Part 5
skill only (single-sentence items), it contains no text-completion or reading
passages, so it does not pretend to mirror the full exam. The data started as a
community dataset and was cleaned up in full — duplicates, misspellings, glued
blanks, empty options, dictionary-definition quizzes and "Which sentence is
correct ?" drills were removed or rewritten as business-context items. See
[`toeic_web_app/BANK_AUDIT.md`](toeic_web_app/BANK_AUDIT.md) for the audit and
the status table.

### FULL TOEIC TESTS practice

The separate full-test list contains 12 source tests with **194 questions each**
(Parts 2–7). Part 1 is not implemented, so this is not a complete 200-question
exam. Listening uses the browser's synthesized speech rather than original
recordings. Part 2 reads the question and the three displayed choices in their
shuffled order; Parts 3–4 read the dialogue or talk, while questions and choices
remain on screen. Dialogue turns are announced as “Man” / “Woman” so roles remain
clear even when only one browser voice is available. The transcript can be
hidden for practice, and audio can be replayed. Where a question needs a chart or
image, the source visual is shown and image-based graphics can be opened at
full size. The same context is retained in mistake review.

After answering, the app shows the Korean explanation for a Korean interface
and the English explanation for other interface languages. If Korean is missing,
it shows available English with a notice; if the required explanation is
missing, it says so rather than inventing one. Most listening questions still
lack an English explanation, although explanations have been added for reviewed
corrections. This behavior also applies to mistake review.

A manual review of the source passages, questions and keys found incorrect and
ambiguous items. Clear errors were corrected; where more than one answer is
supported, each accepted answer is graded correctly. One source question has no
unique answer and is displayed as **not scored**: it does not affect accuracy,
mistakes or XP. Localized warnings flag unresolved source contradictions.
When the bank is first loaded after this update, old mistake counts for items
whose wording or grading changed are cleared because those records did not
store the selected answer; other mistake counts remain.

The source and its answer keys have not been independently authenticated as
official exam material, and the review is not a guarantee that every question
is error-free. Two reading items in New Economy 2018 Test 10 (#101 and #144)
have three distinct options because the source repeats a choice; the missing
distractors are not invented. Image-based graphics have a generic accessible
label, not a full text equivalent. See
[`toeic_web_app/FULL_TESTS_AUDIT.md`](toeic_web_app/FULL_TESTS_AUDIT.md) for
examples, the evidence-based revision registry, review scope, and remaining
limitations. Review rights to third-party materials before redistribution.

The bank and its listening graphics are committed. The raw source tests live in `ALL_TOEIC_TESTS/`; to regenerate the bank from them:

```bash
python3 build_toeic_full.py --all
npm run test:full-bank              # Python source/key and asset checks
npm test                            # JavaScript bank and user-flow checks
```

(The listening graphics were extracted once from third-party material that is not committed; they are static assets now.)

## 🧠 Adaptive practice and mastery

Each card stores an independent numeric mastery score from **0 to 9**. A card counts as mastered in the menu and category progress bars when it reaches level **5 or higher**.

- a correct answer adds one mastery level, capped at 9;
- a wrong answer removes one level, floored at 0;
- every answer updates the card's last-seen time and correct/incorrect counters;
- previously saved levels from older versions are migrated to the current contextual card IDs.

The next review interval is based on the card's new mastery level:

| Mastery | Next review interval | Counts as mastered |
|:---:|---:|:---:|
| `0` | immediately eligible | No |
| `1` | 1 hour | No |
| `2` | 6 hours | No |
| `3` | 1 day | No |
| `4` | 3 days | No |
| `5` | 7 days | Yes |
| `6` | 14 days | Yes |
| `7` | 30 days | Yes |
| `8` | 90 days | Yes |
| `9` | 180 days | Yes |

Due and struggling cards are selected before the remaining pool whenever the round has room. Other slots combine priority-ranked cards with random exploration, which keeps new and less frequently selected material in circulation.

A card is considered **hard** when either:

- it has more incorrect answers than correct answers; or
- it has been seen and still has mastery below level 2.

The HARD WORDS entry in the category list (shown only while at least one card meets those rules) displays the current number of eligible cards and starts a round of up to ten of the hardest.

Typed recall is introduced only after a card has been seen once. Matching ignores capitalization and punctuation. When a translated definition contains several comma-, semicolon-, slash-, or pipe-separated glosses, entering any one complete gloss is accepted.

## 📚 The 600-card word bank

The canonical dictionary contains:

- **600 contextual cards**;
- **50 categories**;
- exactly **12 cards per category**;
- **600 stable unique card IDs**;
- **598 unique English terms**.

Two English terms appear in more than one context. Their category-specific cards retain independent mastery and answer history.

<details>
<summary><strong>View all 50 categories</strong></summary>

`Contracts` · `Marketing` · `Warranties` · `Business Planning` · `Conferences` · `Computers` · `Office Technology` · `Office Procedures` · `Electronics` · `Job Advertising and Recruiting` · `Applying and Interviewing` · `Hiring and Training` · `Salaries and Benefits` · `Promotions, Pensions, and Awards` · `Shopping` · `Ordering Supplies` · `Shipping` · `Invoices` · `Inventory` · `Banking` · `Accounting` · `Investments` · `Taxes` · `Financial Statements` · `Property and Departments` · `Board Meeting and Committees` · `Quality Control` · `Product Development` · `Renting and Leasing` · `Selecting a Restaurant` · `Eating Out` · `Ordering Lunch` · `Cooking as a Career` · `Events` · `General Travel` · `Airlines` · `Trains` · `Hotels` · `Car Rentals` · `Movies` · `Theater` · `Music` · `Museums` · `Media` · `Doctors Office` · `Dentists Office` · `Health Insurance` · `Hospitals` · `Pharmacy` · `Correspondence`

</details>

Every card includes:

- an English term and category;
- Russian and Korean translations;
- an English example sentence;
- Russian and Korean versions of the example;
- a stable contextual ID used for independent progress tracking.

The runtime sanitizer validates the dictionary before it reaches the game. In normal browsers, JSON parsing and sanitization run off the main thread in a Web Worker; a main-thread fallback is available when module workers cannot start.

## 🌍 Languages and study direction

The main interface is localized in three languages. The active interface language also controls the study translation:

| Interface | Questions, definitions, and translated examples | Typeface |
|---|---|---|
| **English** | English ↔ Russian | Press Start 2P |
| **Русский** | English ↔ Russian | Press Start 2P |
| **한국어** | English ↔ Korean | Mulmaru |

The initial language follows a supported browser language when no preference has been saved. Change it from Settings at any time; the choice is remembered locally. Category names and English vocabulary terms remain in English in every interface mode (the "All" category filter is a UI control and is translated).

Strings are fetched lazily per language — `i18n/<lang>.json` in development, `assets/i18n/<lang>.json` in the build — and the service worker precaches them for offline use. A response that is not valid JSON (for example an SPA fallback page) is treated as a miss so the other location is tried, a failed language is never cached as "loaded", and when nothing can be fetched the UI keeps its built-in English labels instead of showing raw keys such as `select_mode`.

## 🎨 Themes, sound, and pronunciation

Six visual themes change the atmosphere without changing the learning rules:

- 💜 **Cyberpunk** — neon pink and cyan with CRT energy;
- 🌃 **Midnight** — deep blues and violet;
- 🟢 **Matrix** — green terminal glow;
- 🌅 **Sunset** — warm retro dusk;
- 📟 **3310** — monochrome Nokia-inspired LCD;
- ⬛ **Mono** — high-contrast black and white.

Correct, incorrect, navigation, and hover effects are synthesized with the Web Audio API. Sound can be disabled in Settings.

Tap or click the current prompt to hear it through the browser's Speech Synthesis API. In TOEIC fill-in questions, an underscore blank is a short pause in the audio; the correct answer is not spoken. English terms in answer explanations and review cards can also be pronounced on demand. Voice availability and quality depend on the browser, operating system, and installed voices.

The interface includes visible keyboard focus, modal focus trapping, a skip link, touch-sized controls, responsive layouts, and reduced-motion handling through `prefers-reduced-motion`.

## ☁️ Progress, accounts, and backups

Local play does not require an account.

- Guest card progress and XP are stored in the browser.
- **TRY** requests anonymous Firebase authentication when available, while guest learning data remains in the local guest namespace.
- Email/password accounts synchronize card progress and XP through Firebase Auth and Firestore.
- Guest and email-account data use separate local namespaces.
- When an email account is opened with existing guest data, the game asks whether to merge it.
- A merge keeps the strongest mastery, latest last-seen time, and largest answer counters for each card, then adds guest XP to account XP.
- The daily streak, language, theme, and sound preference remain local to the current browser rather than syncing through Firestore.
- Backups can export and restore progress, XP, language, theme, and sound preference as JSON.
- Progress can be reset locally, with an additional choice to clear synchronized progress and XP for the current account.
- If Firebase is unavailable, local gameplay, progress, and backups continue to work.

### What is stored

Guest learning data is written to `localStorage`. Pressing TRY can create a Firebase anonymous user ID, but it does not require a name or email. Registering an email account stores authentication data in Firebase Auth and stores the username, email, XP, card progress, and synchronization timestamps in that user's Firestore document.

### Account deletion

Email accounts can be deleted from Settings after typing the localized confirmation word and re-entering the account password. Deletion is intentionally strict:

1. The password is verified before any pending progress or XP sync is canceled.
2. Account sync is then frozen and any cloud writes already in flight are allowed to finish.
3. Firestore atomically creates a minimal `deletedUsers/{uid}` tombstone and deletes the `users/{uid}` progress document while the user is still authenticated.
4. Only after cloud progress is removed is the Firebase Auth user deleted.
5. Local account-scoped progress, XP, and auth markers are cleared last.

If cloud progress cannot be deleted, the Auth account is kept and the user is asked to retry, avoiding orphaned cloud data. The tombstone prevents late writes from another tab or device from recreating the deleted progress document. If Auth deletion fails after cloud progress has already been removed, this browser also keeps a local deletion marker; the user can sign in again and retry deleting the remaining Auth account.

The included Firestore rules restrict each `users/{uid}` document to the matching authenticated user. The Firebase web configuration is public client configuration, not an administrator credential; authorization is enforced by Firebase Auth and Firestore Security Rules.

## 📱 Install and play offline

Pixel Word Hunter is a Progressive Web App. Open it in a supported browser and use **Install** or **Add to Home Screen** when offered.

After one successful production load and Service Worker installation, the application shell, fonts, icons, all three interface language files, the versioned word bank, and the Part 5 TOEIC bank are precached. The word bank also uses a network-first runtime cache so a deployed dictionary update can replace the previous offline copy. The much larger FULL TOEIC TESTS bank and its graphics are deliberately not precached — they would add ~4 MB to every first install. Instead the bank is cached by the service worker the first time the mode is opened online, and entering the mode prefetches the graphics in the background, so the whole mode works offline from then on. The core game needs nothing beyond the first load.

A completely new browser profile still needs one online visit before offline mode can work. FULL TOEIC TESTS additionally needs the mode itself to be opened online once — then the bank and its graphics are served from the service worker. Authentication, cloud synchronization, password recovery, and downloading a missing system speech voice can still require a connection.

On platforms that expose PWA shortcuts, the installed app provides:

- **Quick Round** — opens an ALL-category hunt;
- **Hard Words** — opens the current hard-word queue.

## 🚀 Play now

**[Open Pixel Word Hunter →](https://pixelwordhunter.pages.dev)**

The game runs in a modern desktop or mobile browser. No account is required to start.

## 🛠 Built with intention

Pixel Word Hunter is a small, framework-free web game built with:

- vanilla JavaScript and semantic HTML;
- CSS custom properties for six themes;
- a Web Worker for off-main-thread dictionary parsing and sanitization;
- Web Speech API for on-demand pronunciation;
- Web Audio API for synthesized sound effects;
- Vite for development and production builds;
- Firebase Auth and Firestore for optional account synchronization;
- Workbox-powered PWA precaching and runtime caching;
- Content Security Policy and per-user Firestore rules;
- Vitest, jsdom, and ESLint for automated checks.

The application keeps the learning loop understandable and avoids a heavy front-end framework.

## ⌨️ Keyboard controls

The whole game is playable without a mouse: every screen moves focus into
itself when it opens, so `Tab` never restarts from the top of the page. Press
`?` — or open Settings and tap `⌨ KEYS` — at any time to see the same list
inside the app.

| Key | Action |
|:---:|---|
| `1` – `4` | Answer a Word Quiz question |
| `1` – `4` / `A` – `D` | Answer a TOEIC question |
| `↑` `↓` `←` `→` | Move between the answer options, list buttons, and screen controls |
| `←` `→` | Previous / next question inside a TOEIC test |
| `1` / `2` | Pick a mode on the mode-chooser screen |
| `1` – `9` | Pick a category or test from the list |
| `Enter` / `Space` | Start from the menu, activate the focused control, continue after a review |
| `Tab` / `Shift+Tab` | Move through controls; focus remains inside open dialogs |
| `Esc` | Close the open dialog, then step back a screen (round → menu, tests → test list) |
| `/` | Jump to the category search field |
| `M` | Sound on / off |
| `?` | Show the shortcut list |

Shortcuts are matched by physical key position as well as by character, so
`A` – `D`, `M`, `/`, and `?` keep working on a Russian or Korean keyboard
layout, where those keys type `ф`, `ь`, `.`, and `Shift`+`7` instead. Typed
recall and auth forms keep their text fields untouched: shortcuts stay out of
the way whenever a field has focus, except `Esc`, and `Enter`/`Space` never
answers by itself — it moves focus onto the first option, and the next press
picks it.

## 🧪 For developers

### Requirements

- Node.js **24.21+** (matching `.node-version` and `engines` in `package.json`);
- npm;
- Python 3 only for the FULL TOEIC bank regression checks and regeneration (`npm run test:full-bank`, `build_toeic_full.py`) — editing the dictionary needs no Python;
- optional Firebase CLI access for deploying Firestore rules;
- optional Wrangler access for deploying the Cloudflare static app.

### Run locally

```bash
git clone https://github.com/aalmaz1/pixelwordhunter.git
cd pixelwordhunter
npm ci
npm run dev
```

Open the URL printed by Vite.

### Quality checks

```bash
npm run lint
npm test
npm run build
```

The current suite checks dictionary size and required data, usable Korean content, contextual word IDs, option fairness, SRS selection and long-term levels, hard-word selection, sanitization, the TOEIC bank (no duplicates, no repeated or empty options, no glued blanks, honest part names) and its mistake-review flow (missed items listed, pool cleared by a correct answer, empty pool handled), i18n key parity and coverage (every key used in the markup or scripts exists in all three languages), runtime language loading in both the dev and production layouts, storage validation and migration, progress merging, final local saves, state-update batching, and the keyboard flow (focus lands inside each new screen, digits and arrows drive a round, `Esc` steps back, and `Enter` never fires a focused button twice).

The automated suite does not currently perform live Firebase network tests or a full browser installation/offline integration test. A successful production build still verifies that Vite and Workbox can generate the deployable PWA assets.

### Useful commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the Vite development server with HMR |
| `npm run build` | Create the production app in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |
| `npm test` | Run the Vitest suite once |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run test:full-bank` | Python regression checks for the full TOEIC bank |

### The dictionary

The canonical dictionary is `public/words_optimized.json`. It ships in a compact single-letter key format to keep it small (`i`=id, `c`=category, `e`=eng, `r`=rus, `E`=exampleEng, `R`=exampleRus, `k`=kor, `K`=exampleKor). `sanitize.js` reads both this format and the long key names, so hand-written long-key data keeps working. Edit the JSON directly — `npm test` enforces 600 cards with unique contextual IDs and non-empty English/Russian/Korean translations, and Korean examples. Keep the 600-card / 50-category × 12-cards structure when editing (see Contributing); only the ID/field checks run automatically today.

### Project map

```text
index.html                    app shell, screens, dialogs, and metadata
app.js                        game flow, audio, speech, auth, and review UI
store.js                      central reactive application state
data.js                       dictionary loading and adaptive scheduler
data.worker.js                off-main-thread parsing and sanitization
sanitize.js                   shared dictionary sanitizer
storage.js                    local saves, backups, migration, XP, and cloud sync
ui.js                         category rendering and accessibility helpers
i18n.js                       lazy interface-language loading
style.css                     responsive UI, fonts, motion rules, and six themes
firebase-config.js            lazy Firebase initialization and auth bridge
firestore.rules               per-user Firestore security rules
firebase.json                 Firebase CLI rules configuration
public/words_optimized.json   canonical 600-card dictionary
public/_headers               cache headers and anti-framing security headers
i18n/                         English, Russian, and Korean interface strings
toeic_web_app/                TOEIC banks (JSON, dynamically imported) and audit reports
assets/                       fonts, licenses, and PWA icons (icon-192/512/512-maskable)
public/favicon.ico, favicon-32.png, apple-touch-icon.png, robots.txt  static public assets
ALL_TOEIC_TESTS/              raw full-test sources used by the regeneration pipeline
tests/                        Vitest/jsdom unit and data-integrity tests, plus the Python FULL-bank regression suite (test_build_toeic_full.py)
eslint.config.js              ESLint configuration
package.json / package-lock.json  npm scripts and pinned dependency tree
vite.config.js                Vite build, Vitest, Web Worker, and PWA configuration
wrangler.jsonc                Cloudflare static-asset deployment configuration
```

### Firebase

The public Firebase web client configuration is included so the deployed game works without environment setup. To use another Firebase project:

1. enable **Email/Password** and **Anonymous** providers in Firebase Authentication;
2. create a Firestore database;
3. replace `FIREBASE_CONFIG` in `firebase-config.js`;
4. deploy the included rules to the selected project.

```bash
npx firebase-tools login
npx firebase-tools deploy --only firestore:rules --project YOUR_PROJECT_ID
```

`firebase.json` maps the CLI to `firestore.rules`. The rules allow a signed-in user to access only `users/{theirUid}`, validate allowed fields and value ranges, and deny every other document path. Do not replace them with open development rules in production.

### Cloudflare deployment

Build and deploy the static assets described by `wrangler.jsonc`:

```bash
npm run build
npx wrangler deploy
```

The production output is generated in `dist/`. The deployed `_headers` file supplies anti-framing headers that cannot be enforced from an HTML `<meta>` policy.

## 🤝 Contributing

Translation corrections, accessibility improvements, scheduler tests, themes, and focused gameplay changes are welcome.

1. Fork the repository.
2. Create a focused branch.
3. Make the change.
4. For dictionary edits, update `public/words_optimized.json` and run `npm test`.
5. Run `npm run lint`, `npm test`, and `npm run build`.
6. Open a pull request with a short description and testing notes.

Dictionary changes must preserve the 600-card / 50-category structure, complete English/Russian/Korean fields, and stable unique contextual IDs unless a deliberate data-format migration accompanies the change.

## 📄 License, attribution, and trademarks

The original project source code is licensed under the **MIT License** — see [`LICENSE`](LICENSE).

Bundled fonts (**Press Start 2P** and **Mulmaru**) are third-party works distributed under the **SIL Open Font License 1.1** — see [`assets/FONT_LICENSES.md`](assets/FONT_LICENSES.md).

The category organization and English term selection are modeled on Lin Lougheed's *600 Essential Words for the TOEIC* (Barron's) — the same 50 topics and term set, reworked with this project's own translations and example corpus. Third-party titles, names, and source works remain the property of their respective owners.

Pixel Word Hunter is an independent, unofficial study project. It is not affiliated with or endorsed by ETS, Barron's, or Lin Lougheed. **TOEIC** is a trademark of Educational Testing Service (ETS).

---

<div align="center">

**© 2026 Khudayberdiev Almaz**

*Built with 💜 and pixels. Happy hunting!* 👾

</div>
