<div align="center">

<img src="images/icon.png" width="128" alt="Dekko icon">

# Dekko

**See what your coding agent changed, and answer it, without leaving the page.**

A fast, native Mac reader for the Markdown that agents write: plans, reports, specs and `CLAUDE.md`.

[![Download](https://img.shields.io/github/v/release/derekforeman/dekko-releases?label=download&color=2f6fea&style=for-the-badge)](https://github.com/derekforeman/dekko-releases/releases/latest)

![macOS 15+](https://img.shields.io/badge/macOS-15%2B-555?style=flat-square&logo=apple)
![Apple silicon](https://img.shields.io/badge/Apple%20silicon-native-555?style=flat-square)
![Notarized](https://img.shields.io/badge/notarized-by%20Apple-2ea44f?style=flat-square)
![Free](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png">
  <img src="images/hero-light.png" alt="Dekko showing an agent's plan: changed blocks and words are highlighted, review comments from Cameron, Sloane and Rooney sit in the margin, with a checklist at 5 of 9 done, a Mermaid diagram, Swift code, a formula, a table and the outline.">
</picture>

## Why Dekko

Agents write and rewrite dozens of Markdown files. Reading them in an editor shows you raw text;
reading them in a browser shows you nothing about what changed. Dekko shows the page the way it
will be read, and marks exactly what the agent did since you last looked.

### 🔍 See every change
New and changed blocks are marked in the margin, changed **words** are highlighted, and removed
text shows where it was. ⌃⌘↓ jumps to the next change. Compare with any git commit, or view the
file as it was.

### ✅ Keep or undo each change
Point at a changed block and choose **Keep** or **Undo**, like reviewing a pull request, but on the
rendered page and without git. Undo puts the old text back into the file; ⌘Z brings it back again.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/review-dark.png">
  <img src="images/review-light.png" alt="Keep and Undo beside a changed block, a removed item marked with a red line, and review comments in the margin.">
</picture>

### 💬 Answer in the file
<img align="right" width="300" src="images/comment-open-dark.png" alt="In a narrow window, comments show as small bubbles; clicking one shows the whole comment with Delete Comment.">

Select text and press ⇧⌘K to leave a review comment. Dekko writes it into the file as
`<!-- review Derek: … -->`, so the agent reads it on its next run, and shows it as a note in the
margin. **Copy for Prompt** (⇧⌘C) copies a passage with its place, `docs/plan.md:40-52`, ready to paste.

### ☑️ Tick the checklist
Click a `- [ ]` box on the page to tick it. A progress bar shows "31 of 72 done", and the outline
counts each section.

<br clear="right">

### 🎨 Everything renders, natively
GitHub-flavoured Markdown, code colouring for over 190 languages, Mermaid diagrams, LaTeX math and
tables. No web view: Dekko draws the page itself, so it opens instantly, even for large files.

### 🔗 Links that go somewhere
`File.swift:42` opens the file at that line (in Dekko or your editor), commit hashes open the
commit, and `#123` opens the pull request.

### 👀 And the rest
- **Live reload:** the page updates the moment an agent saves the file.
- **Agent instructions:** every `CLAUDE.md`, `AGENTS.md` and `.cursorrules` an agent reads in
  this folder, with token counts and warnings.
- **Folder watch:** a notification when a new report appears.
- **Finder:** Quick Look previews and page thumbnails for Markdown files.
- **Terminal:** `dekko plan.md` or `dekko .` opens files and folders.

## Install

1. Download **`Dekko-<version>.zip`** from the [latest release](https://github.com/derekforeman/dekko-releases/releases/latest).
2. Open the zip and drag **Dekko** to your **Applications** folder.
3. Open Dekko. It is signed and notarized by Apple, so it opens without a warning.

Needs macOS 15 or later on a Mac with Apple silicon.

> **Tip:** Finder shows Dekko's page thumbnails after you log out and back in once.

## Updates

Dekko updates itself with [Sparkle](https://sparkle-project.org), the standard updater for Mac
apps distributed outside the App Store.

- Once a day, while Dekko is open, it checks for a new version. When there is one, it shows what is
  new, with **Install Update** and **Remind Me Later**.
- **Dekko ▸ Check for Updates…** checks right away.
- **Settings ▸ General ▸ Check for updates automatically** turns the daily check off.

Every update is signed twice: with an Apple Developer ID (and notarized by Apple), and with a
private update key. Dekko installs an update only if its signature matches the key built into the
app, so nobody else can push an update to you.

## Privacy

No account, no tracking, no analytics. Dekko uses the network for two things only: loading images
that a page links from the web (you can turn that off in Settings), and the daily update check,
which sends only the app's name and version. (GitHub, which hosts the update feed, sees your IP
address, as any website does.)

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/derekforeman/dekko-releases/issues).

<sub>This repository holds the released builds and the update feed (`appcast.xml`, served at
https://derekforeman.github.io/dekko-releases/appcast.xml). The screenshots show the demo page
*Operation: Day Off*.</sub>
