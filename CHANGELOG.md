# Changelog

## 1.0.0 — 2026-12-09

- First release: `/selnoveth:check` reviews an Android project (Gradle, Kotlin/Java, Flutter, React Native, Expo) against a bundled table of selected Google Play policy rules dated 2026-12-08.
- Findings are grouped as Violation, Needs a Play Console declaration, Coming after release (within six months of the release date) or Check manually, with rule number, files, deadline, fix and the official source pages.
- Designed to be read only: the skill is instructed to use only file reading and searching, no web lookups and no file writes, to skip credential files and not to repeat secret values.
- Report layout with a separate Play Console checklist (not counted as findings), rules not applicable with reasons, topics not covered in this version and open questions; official sources on every finding; rules count as in force from the snapshot date or today, whichever is later.
