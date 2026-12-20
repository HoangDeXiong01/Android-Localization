# Android Localization

A mobile-first localization app that fits right in your pocket. Open a file, translate, run QA checks and save it, all from your phone.

**[▶ Try the live demo](https://hoangdexiong01.github.io/Android-Localization/)** — runs in any mobile or desktop browser, no install needed.

> The web demo works the same way as the app, with two differences: files are saved through the browser's download instead of the Documents folder, and some machine translation / Transifex requests may be blocked by the provider's CORS policy (the Android app uses native HTTP and is not affected).

<p align="center">
  <img src="screenshots/xliff-editor.png" alt="XLIFF editor" width="30%">
  <img src="screenshots/strings-xml-editor.png" alt="strings.xml editor" width="30%">
  <img src="screenshots/settings.png" alt="Settings" width="30%">
</p>

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Getting started](#getting-started)
- [Typical workflow](#typical-workflow)
- [Build from source](#build-from-source)
- [Build with GitHub Actions](#build-with-github-actions)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [Privacy and network access](#privacy-and-network-access)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

Android Localization is a single-page web app (`index.html`, no framework and no build step for the UI) that is also packaged as a native Android app with [Capacitor](https://capacitorjs.com/). It is made for translators and developers who need to edit Android resource files or XLIFF files without opening a desktop CAT tool.

- Edit **Android `strings.xml`** (strings, string arrays and plurals) and **XLIFF 1.2** files.
- Translate **plurals** the way the target language needs them, and work safely with **ICU MessageFormat** (`plural`, `select`, `selectordinal`).
- Translate by hand, with machine translation (Google, Gemini, Groq, OpenRouter), or by syncing with **Transifex**.
- Catch mistakes early with configurable **QA checks** and a **glossary**.
- Save back to the original format without disturbing the rest of the file.

## Features

### Formats
- **Two formats:** Android `strings.xml` (strings, string arrays and plurals) and XLIFF 1.2 (`.xlf`, `.xliff`). XLIFF 2.x is not supported.
- **Lossless saving:** `strings.xml` is saved from your original file with only the translated texts replaced, so comments, order, spacing, `xmlns` declarations and untranslated entries stay untouched.
- **Save XLIFF as `strings.xml`:** convert an XLIFF 1.2 file exported from Android resources straight to an Android `strings.xml`.
- **Import translations:** bring translations from another `strings.xml` or XLIFF 1.2 file, match them by key or ID (segments included), review them in an import preview, then fill only empty units or apply all. Quote escaping is converted between the two formats automatically. A plural quantity that the open file has no item for (for example `few` and `many` from a Russian file) goes to an extra form of the matching `<plurals>`.
- **XML error report:** if a file is not valid XML, see the errors and save the report as `.txt`.
- **XLIFF details:** `<group>` inheritance (`translate`, `restype`, `maxwidth`, `maxbytes`, `size-unit`), multi-segment units (`<mrk mtype="seg">`), approval (`approved="yes"`), `<context-group>`, `<note>` with its attributes and `<alt-trans>` proposals.
- **`strings.xml` details:** `translatable="false"`, `formatted="false"` (toggle per unit), `product` variants and comments inherited by the following strings.

### Editing
- **Built for the phone:** a compact, touch-friendly editor that works one-handed, with a Crowdin-style list view and pagination (10, 20, 50, 100 or all units per page, jump to page).
- **Special character bar:** insert `&`, `<`, `>`, quotes, `%%`, `\\`, `\n`, `\t`, `@` and `?` in the correct escaped form for the current format (and unescaped inside CDATA).
- **Character counter:** the target text is counted against its own `maxwidth` / `maxbytes` limit and turns red when over.
- **Show whitespace:** spaces shown as `•` and line breaks as `¬` without changing the text.
- **Auto indent:** a new line keeps the leading spaces or tabs of the previous one.
- **Approve and hide:** approve XLIFF units, and hide or unhide units (`translate="no"` in XLIFF, `translatable="false"` in `strings.xml`). Hidden units can be exported as `translatable="false"` or left out.
- **Undo changes:** revert edited units to the text they had when the file was opened.

### Plurals (`strings.xml`)
- **One card per `<plurals>`:** the source of every form (`[One]`, `[Other]`, ...) on top, then one box per plural form (`Form:Zero`, `Form:One`, `Form:Two`, `Form:Few`, `Form:Many`, `Form:Other`). Select, hide and `formatted="false"` apply to the whole element, and the toolbar and the special character bar act on the box you are typing in.
- **Forms follow the target language:** the boxes are the plural categories (CLDR) of the target language, for example Vietnamese: Other; English: One and Other; French: One, Many and Other; Russian: One, Few, Many and Other; Arabic: all six. `Other` is always there. For a **custom language**, choose its forms with the chips in the language dialog; typing a code such as `ru-UA` starts with the forms of `ru`.
- **Forms the file does not have:** a form the language needs and the file lacks (Few and Many for Russian, from an English source with One and Other) is saved as a new `<item quantity="...">` after the last item.
- **Forms the language does not use:** an untranslated one is left out of the saved file (an English `one` in a Vietnamese file). One that holds text stays visible with a "not used" tag and a small notch-shaped **×** that deletes it.
- **Missing forms:** an empty form the language needs is tagged "needed" once the plurals has some text, and QA reports it. Save asks for confirmation when some plurals are incomplete.
- **Counted once:** the edited, selected, hidden and QA counters count a `<plurals>` as one string.
- **Bulk actions:** *Copy source* also fills the missing forms (from the source of `other`), *Machine translate* skips forms the language does not use, and *Undo* clears the extra forms.
- **XLIFF:** plural forms stay separate units there, each with its own `Form:` context.

### ICU MessageFormat
Turn on **ICU MessageFormat** in Settings. It affects strings in `strings.xml` and XLIFF alike.

- **Highlight:** `{name}`, `{n, number}`, `date`, `time`, `plural`, `select` and `selectordinal` (with `#` and `offset:`) are highlighted in the source and the translation. The `choice` type is not supported. Quote rules are applied as ICU reads them, so `'{name}'` is a literal and the French `l'{item}` quotes the argument (QA flags it).
- **QA (ICU plural / select messages):**
  - an argument that is missing or extra, and a `{` or `}` that is missing or misplaced;
  - no `other` branch, an empty or duplicate branch, a translated or misspelled keyword (`pluriel`, `plurall`, with a "did you mean" hint);
  - plural forms the target language needs or does not use, missing `=0` / `=1` branches, a changed `offset`, a plural branch without `#`;
  - select values that were translated or are missing, and a block whose type changed.
  `selectordinal` is checked for `other` and keywords only, not per language.
- **Machine translation:** the free engines (Google, MyMemory) never see the ICU syntax: it is replaced by tokens and restored, and only the words inside the branches are translated. The AI providers get a rule to keep the structure and to write each branch in the form of its plural category.
- **Branches match the target language:** before any engine translates, each outermost `{n, plural, ...}` gets the branches of the target language. A form it needs and the source lacks is added (a copy of `other`), a form it does not use is dropped, and `=0` / `=1` and `other` stay. `select` and `selectordinal` are not changed.
- **The answer is checked:** if the structure differs from what was sent (a token moved to another branch, a branch that lost its words), the answer is flagged. A free engine that does this is replaced by the other one, and in bulk translation the unit is translated again on its own. Quoted literals such as `'{name}'` are protected from engines that drop apostrophes.

### QA checks
- **Placeholders and tags, spaces and line breaks, double spaces, end punctuation, numbers, valid XML, glossary terms, unescaped quotes, backslashes and `%` in `strings.xml`, missing or unused plural forms in `strings.xml`, ICU plural / select messages, and max length.**
- **Configurable:** turn each check on or off, and choose whether to also check hidden and approved units.

### Glossary
- **Your own terminology:** get warnings when a translation ignores it.
- **Import CSV, TSV or TBX:** choose the delimiter, header row, and source and target columns before importing.

### Similar translations
- **Find earlier translations of similar source text** in the same file, with four algorithms (Levenshtein by characters or words, Dice, Jaccard), a minimum match percentage, and comparison by source or target.
- **Alt-trans tab:** see the `<alt-trans>` proposals (TM / MT matches) stored in an XLIFF unit.

### Machine translation
- **Providers:** Google (free, with MyMemory), Gemini, Groq and OpenRouter. Bring your own API keys for the AI providers; keys stay on the device.
- **Context-aware AI:** choose what is sent with each text: key name, comments or XLIFF context, group purpose and `restype`, notes, and length limits and validation rules. Add your own notes for the AI (tone, app type, terms to keep).
- **Several suggestions:** ask the AI for up to 6 alternatives and pick one.
- **Plurals and ICU aware:** the AI is told which plural form it is translating, and ICU blocks are protected and adapted to the target language (see [ICU MessageFormat](#icu-messageformat)).
- **Faster bulk translation:** merge several units into one request (2 to 30), with automatic retry of any unit that comes back incomplete.
- **Rate limit and model list:** set requests per minute, load the available models from the server, and test the connection.

### Transifex Sync
- **Transifex REST API v3:** connect a project with an API token and a Transifex project URL (`https://app.transifex.com/<org>/<project>/`) or project identifier (`o:<org>:p:<project>`). The token is stored on the device and sent only to Transifex.
- **Choose a resource and language:** load the project's resources, select the target language, and use the corresponding Transifex language code (for example, `vi`, `pt_BR` or `zh_CN`). Language selection can stay linked to the editor's target language.
- **Download source:** fetch the selected resource's source file and open it in the editor.
- **Download translations:** import the selected language's translations into the currently open file through the import preview, where you can fill empty units or apply overwrites.
- **Push translations:** upload translated content from the open `strings.xml` or XLIFF 1.2 file to the selected resource. Untranslated entries are skipped; a `<plurals>` is pushed when every form its language needs is translated (forms the language does not use are not required), and a string array only when every item has a translation. Existing translations for that language may be overwritten.
- **Sync log:** inspect API requests, job progress, response status and timing, or copy and clear the log. The API token is not included in log entries.

### Search, filters and sorting
- **Search** keys, IDs, source, context, notes and translation text (including the extra plural forms), each scope switchable, with optional regex.
- **Up to 18 sort orders:** edited, machine-translated, QA issues, clipboard, arrays first and plurals first (`strings.xml`), unapproved, hidden, untranslated, empty, same as source, longest or shortest source or target, over max length and `formatted="false"`. A plurals counts as empty while a form its language needs has no text.
- **Marks:** units affected by a bulk action are highlighted until you clear the marks.

### Bulk actions
- **Machine translate, approve or unapprove, hide or unhide, copy source, undo, save to or clear the clipboard** on many units at once.
- **Smart selection:** select all shown, and deselect hidden, translated or approved units from the selection.
- **Safe by default:** actions that change group-level attributes (such as `translate` or `approved`) warn you before they are applied.

### Per-unit clipboard
- **Keep alternative translations** next to a unit and swap them in when needed.

### Languages
- **Target language picker** with search, plus custom languages by code and optional name, each with its own plural forms.

### Session and appearance
- **Session restore:** your edits, approvals, clipboards, filters, sort order and page are kept on the device and can be restored on the next launch.
- **Themes:** light, dark or follow the system, with 8 accent colors.

### Save and share
- **Export to the Documents folder** or through the Android share sheet.

## Getting started

### Option 1: use it in the browser

Open the [live demo](https://hoangdexiong01.github.io/Android-Localization/) on your phone or computer. Nothing is installed and no account is needed. Saved files are downloaded through the browser.

### Option 2: install the Android app

1. Open the project's **Releases** page on GitHub and download the latest `.apk`.
2. Allow installing apps from your browser or file manager when Android asks.
3. Open the APK and install it.

Signed releases are named `Localization-<versionName>-<versionCode>-signed.apk`; debug builds are named `...-debug.apk`. You can also [build the APK yourself](#build-from-source).

### Option 3: run it locally

The UI is one static file, so any static server works:

```bash
git clone https://github.com/HoangDeXiong01/Android-Localization.git
cd Android-Localization
npx serve .          # or: python3 -m http.server 8080
```

Then open the printed address in a browser.

## Typical workflow

1. **Open** a `strings.xml` or XLIFF 1.2 file, or download one from Transifex.
2. **Pick the target language** (search the list, or add a custom code).
3. **Translate** unit by unit (for a `<plurals>`, fill the box of each form your language needs), or select many units and use **Bulk actions** to machine translate them.
4. **Review:** sort by *QA issues*, *untranslated* or *same as source*, and fix what the QA checks flag.
5. **Import** existing translations from another file if you have them, and check the import preview before applying.
6. **Approve** finished XLIFF units.
7. **Save** to the Documents folder, share the file from the Android share sheet, or push the result back to Transifex.

## Build from source

The Android project is generated by Capacitor and is **not** stored in the repository (`android/`, `www/`, `dist/` and `node_modules/` are git-ignored).

### Requirements

- Node.js 24 (the version used by CI)
- JDK 21
- Android SDK with the licenses accepted (Android Studio installs this for you)

### Steps

```bash
# 1. Install dependencies
npm install

# 2. Copy the web app into www/ and create the Android project
npm run build:web
npx cap add android
npx cap sync android

# 3. Generate launcher icons and splash screens from assets/
npm run assets

# 4. Set versionName / versionCode and add the storage permissions
VERSION_NAME=1.0.0 VERSION_CODE=1 node scripts/configure-android.mjs

# 5. Build a debug APK
cd android
./gradlew assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/`. To open the project in Android Studio instead, run `npx cap open android`.

After changing `index.html`, run `npm run android:sync` to copy it into the Android project again.

### npm scripts

| Script | What it does |
| --- | --- |
| `npm run build:web` | Copies `index.html` into `www/` (Capacitor's `webDir`). |
| `npm run assets` | Runs `capacitor-assets generate --android` using the images in `assets/`. |
| `npm run android:add` | Runs `cap add android` to create the native project. |
| `npm run android:sync` | Runs `build:web`, then `cap sync android`. |

### What `configure-android.mjs` does

Run it once after `cap add android`. It reads `VERSION_NAME` and `VERSION_CODE` from the environment, validates them, and patches `versionName` / `versionCode` in `android/app/build.gradle` (or `.kts`). It also adds `READ_EXTERNAL_STORAGE` and `WRITE_EXTERNAL_STORAGE` (limited to Android 10 and older with `maxSdkVersion="29"`) to `AndroidManifest.xml`, which the Filesystem plugin needs to write to Documents on those versions.

## Build with GitHub Actions

Two workflows live in `.github/workflows/`. Both run **manually only**: open the **Actions** tab, pick the workflow and press **Run workflow**.

### Build Android APK (`build.yml`)

| Input | Description |
| --- | --- |
| `version_name` | App version, for example `1.0.0`. Also used as the release tag `v<version_name>`. |
| `version_code` | Positive integer that must increase with every release. |
| `sign_apk` | On: build a release APK and sign it with your keystore. Off: build a debug APK signed with the debug key. |
| `create_release` | Create (or update) a GitHub Release and attach the APK. Unsigned builds are marked as pre-release. |

The workflow validates the inputs, installs the latest dependencies, builds the web app, creates the Android project, generates icons, patches the version, builds with Gradle, then zipaligns and signs the APK. The result is uploaded as a workflow artifact named `apk-<version_name>-<version_code>`.

#### Signing secrets

For signed builds, add these under **Settings → Secrets and variables → Actions**:

| Secret | Required | Description |
| --- | --- | --- |
| `KEYSTORE_BASE64` | yes | Your keystore file, base64 encoded. |
| `KEYSTORE_PASSWORD` | yes | Keystore password. |
| `KEY_ALIAS` | yes | Alias of the key inside the keystore. |
| `KEY_PASSWORD` | no | Key password. Falls back to `KEYSTORE_PASSWORD`. |

To create a keystore and encode it:

```bash
keytool -genkeypair -v -keystore release.jks -alias my-key \
  -keyalg RSA -keysize 2048 -validity 10000

base64 -w0 release.jks     # macOS: base64 -i release.jks
```

Keep the keystore and its passwords safe. Updates to an installed app must be signed with the same key. Never commit the keystore to the repository.

### Deploy demo to GitHub Pages (`pages.yml`)

Copies `index.html` to a `_site/` folder and publishes it with GitHub Pages. In **Settings → Pages**, set the source to **GitHub Actions** once, then run the workflow whenever you want to update the demo.

## Project structure

```
.
├── index.html                  # The whole app: UI, styles and logic
├── capacitor.config.json       # Capacitor config (app id, webDir, native HTTP)
├── package.json                # npm scripts and Capacitor dependencies
├── assets/                     # Source images for icons and splash screens
├── screenshots/                # Images used in this README
├── scripts/
│   ├── build-web.mjs           # Copies index.html into www/
│   └── configure-android.mjs   # Sets version and storage permissions
├── .github/workflows/
│   ├── build.yml               # Build / sign / release the APK
│   └── pages.yml               # Publish the web demo
├── LICENSE.md                  # AGPL-3.0
└── README.md
```

Generated and git-ignored: `node_modules/`, `www/`, `android/`, `dist/`, `package-lock.json`.

## Tech stack

- **UI:** plain HTML, CSS and JavaScript in one file, with no framework and no runtime dependencies.
- **Native shell:** [Capacitor](https://capacitorjs.com/) (app id `com.hoangdexiong01.localization`).
- **Capacitor plugins:** `@capacitor/filesystem` (save to Documents), `@capacitor/share` (share sheet), `@capacitor/browser` and `@capacitor/app` (open links), plus the built-in `CapacitorHttp` for native requests that avoid browser CORS limits.
- **Storage on the device:** `localStorage` for settings and `IndexedDB` for the open file and your edits.
- **CI:** GitHub Actions, Node.js 24, Temurin JDK 21.

## Privacy and network access

There is no backend, no account and no analytics. Your files stay on the device and are processed locally. Settings are kept in `localStorage`, and the open file with its edits is kept in `IndexedDB` so it can be restored after the app closes.

The app only contacts a server when you use the matching feature:

| Feature | Server |
| --- | --- |
| Google machine translation | `translate.googleapis.com` |
| MyMemory | `api.mymemory.translated.net` |
| Gemini | `generativelanguage.googleapis.com` |
| Groq | `api.groq.com` |
| OpenRouter | `openrouter.ai` |
| Transifex Sync | `rest.api.transifex.com` |

When you machine translate, the text of the units you translate (and any context you chose to include) is sent to the selected provider. API keys and the Transifex token are stored on the device and sent only to their own service. Do not use machine translation on confidential text unless you accept the provider's terms.

## Limitations

- XLIFF 2.x is not supported (XLIFF 1.2 only).
- In the web demo, some providers can block requests because of CORS. Use the Android app, which sends requests natively.
- Pushing to Transifex may overwrite existing translations for the selected language.
- A `<plurals>` is pushed to Transifex only when every form its language needs is translated, and a string array only when every item is.
- The plural card is for `strings.xml`; XLIFF plural forms stay separate units.
- The ICU `choice` type is not supported, `selectordinal` is not checked per language, and a plural nested inside another plural is not adapted to the target language before machine translation.
- Session data lives in the browser or app storage. Clearing site data or app data removes it, so save your work.

## Troubleshooting

**A plurals shows fewer boxes than its source has forms.** The boxes follow the target language. Pick another language, or for a custom language switch on the forms it needs in the language dialog. A form the language does not use that holds text stays visible with a "not used" tag.

**The file does not open.** It may not be valid XML. The app shows the XML errors and lets you save the report as `.txt`.

**Machine translation fails in the browser.** This is usually CORS. Try the Android app, or another provider.

**Transifex returns an authorization error.** Check the API token, and that the project URL or `o:<org>:p:<project>` identifier is correct and the token has access to that project.

**The workflow stops at "Check signing secrets".** Add `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD` and `KEY_ALIAS`, or run again with `sign_apk` turned off.

**Gradle cannot find `build.gradle`.** Run `npx cap add android` before `scripts/configure-android.mjs`.

**I changed `index.html` but the app did not change.** Run `npm run android:sync` and rebuild.

## Contributing

Issues and pull requests are welcome at <https://github.com/HoangDeXiong01/Android-Localization>.

1. Fork the repository and create a branch.
2. Edit `index.html` (all app code is in this file) and test it in a browser, ideally on a phone-sized screen.
3. Check that both `strings.xml` and XLIFF 1.2 files still open, edit and save correctly.
4. Open a pull request that describes what changed and why.

By contributing, you agree that your contribution is licensed under the AGPL-3.0.

## License

Licensed under the [GNU Affero General Public License v3.0](LICENSE.md) (AGPL-3.0).
