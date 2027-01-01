# BRACU Study Planner - rebuild plan

## Goal
A private study planner for BRACU students. Your data stays on your device. No accounts, no database, no analytics.

## Repository layout
```
desktop/    Java app (Windows, Linux, macOS)
web/        Web app (added in phase 2)
shared/     Course list and save-file format used by both (phase 1)
docs/       This plan
```

## Phase 0 - restructure (prepared)
- Unzipped the Java source into `desktop/`
- Removed `README.md`, `index.html`, `StudyPlanner.zip`, compiled `target/` files and the old README inside the zip
- Added `.gitignore`
- Not yet verified: a compile run (the build server could not be reached)

## Phase 1 - one save format and fix data risks
Do this first so web and desktop never disagree.

| Problem in current code | Effect | Fix |
|---|---|---|
| Save writes straight over `student_data.json` | A crash mid-save can corrupt it | Write a temp file, then swap it in, and keep one backup |
| A corrupt file loads as "no profile" | Setup opens and the next save overwrites your data | Show an error and offer the backup |
| Retake grades are left out of CGPA | CGPA can be wrong | Replace the old grade with the new one (confirm BRACU's rule) |
| A very short student ID passes validation | Profile creation crashes | Require 8 or 10 digits |
| CGPA counts courses, not credits | Wrong for 4-credit courses such as CSE400 | Calculate by credits |

Save format: versioned JSON (`"schemaVersion": 1`) with the same fields in both apps.

## Phase 2 - web version
- Static Next.js site, hosted on GitHub Pages
- **Export** and **Import** buttons for the JSON file
- Browser storage keeps progress between visits, with a "clear my data" button
- No network requests with user data: self-hosted fonts, no third-party scripts, strict Content Security Policy
- Check every imported file against the format before using it
- Remind the user to export, because clearing the browser erases progress
- GitHub Pages can still log visitor IP addresses, so the privacy note should say so

## Phase 3 - desktop polish
- Remove Spring Boot (a desktop app this size does not need it)
- Add tests for CGPA, saving and loading
- Same export and import as the web app
- Redesign setup, error messages and empty states

## Phase 4 - installers
- GitHub Actions builds with `jpackage`: `.exe` (Windows), `.deb` and `.rpm` (Linux), `.dmg` (macOS)
- Publish under GitHub Releases with checksums
- Unsigned installers show warnings on Windows and macOS. Signing costs money, so decide later

## Privacy: what we can promise
- **Yes:** your data is never sent to us or any server.
- **No:** "it can never be stolen". Anyone or any malware with access to your device can read a plain JSON file.
- **Option:** passphrase encryption for the save file and exports. A forgotten passphrase means the data cannot be recovered.

## Later
A database only if users ask for sync. It should be opt-in and encrypted on the device first.

## Decisions for you
1. Should the web version use your newer course planner design (3D logo, four strategies) or copy the Java app's features first?
2. Add passphrase encryption in version 1?
