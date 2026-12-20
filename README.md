# One Word Away

A lightweight offline pass-and-play hidden-role party game for Android, written in Java.

## Game features

- 3–16 players, with configurable impostors
- Private role handoff, clue round, discussion, group vote, runoff, and final team guess
- Five bundled word packs
- Local player roster and settings
- Optional vibration; no audio or network requirement

## Source and design

- [Download the Android source, plan, and diagram](./One-Word-Away-Deliverables.zip)
- [Product requirements and implementation plan](./One-Word-Away-PRD-and-Plan.md)
- [System architecture diagram](./One-Word-Away-System-Map.png)

## Build notes

Open the `OneWordAwayAndroid` folder in Android Studio. The project uses Java, Android Gradle Plugin 8.13.2, Gradle 8.13, and JDK 17. It targets Android API 36 and has a minimum API level of 23. A Gradle wrapper is not included.

Unit tests are included for roster validation, role counts, category selection, and state transitions. They have not been run in this workspace because Java, Gradle, and the Android SDK were unavailable. The source received static checks only.
