# One Word Away — pre-implementation blueprint

**Status:** product specification for the Java implementation in [OneWordAwayAndroid](OneWordAwayAndroid/README.md). The source project is in place; build and test execution are pending an Android toolchain.  
**Working title:** One Word Away (temporary original identity; name and visual design can be changed before implementation).

## 1. Research assumption

“Impostor” describes several party-game variants, so this plan does not assume one app is the canonical reference. It uses the familiar **single-device, secret-word, hidden-role** variant: players privately see a shared word, the impostor does not, players give clues, discuss, and vote. A current Google Play listing describes that flow and an optional final word guess by a caught impostor ([Google Play reference listing](https://play.google.com/store/apps/details?id=com.cuelabs.imposter)). A separate developer how-to page describes the same pass-and-play word flow ([TAO Studio: how to play](https://taostud.io/imposter/)). These are mechanic and UX references only; the proposed app will use original naming, copy, artwork, and interface.

## 2. Product requirements

### Target users and core experience

Friends and families, typically 3–16 people together, share one Android phone. A host sets up the group and options, passes the device around for private role cards, then records the group’s vote. The app should make a round understandable without a moderator reading a rulebook and should work without a network connection.

### MVP features

- Player roster: add, edit, remove, and reorder names; reject blank names and case-insensitive duplicates; require 3–16 players.
- Round setup: choose one built-in category, impostor count, and whether impostors receive a short category hint. Keep at least two regular players by limiting impostors to 1 through player-count minus 2.
- Prompt and roles: select one word from the chosen pack; assign the configured number of impostors without duplicates; show regular players the word and impostors their distinct instruction.
- Private handoff: each player taps to reveal their card, then taps **Hide & Pass** before handing over the phone. Do not reveal the next card automatically. Hide the card on leaving the screen or returning from the background.
- Round guidance: explain one-word clues, open discussion, and a group vote. The group votes aloud or points; the host enters the selected player. No digital ballots are collected.
- Results: reveal the vote target, all roles, and the secret word. Offer **New round** and **Back to setup**.
- Settings: optional vibration toggle and a short rules/help screen. Include a sound-service interface with a no-op implementation; add no sound or audio files.
- Offline data: include several packs such as Food, Animals, Places, Objects, and Activities. Keep packs in a data file so new packs do not change game logic. Save the roster and vibration preference locally only.

### Game rules selected for the MVP

1. Start with 3–16 distinct players. A round must have at least two regular players and at least one impostor.
2. The host chooses a category and impostor count. The app selects one word and assigns roles for the round.
3. Players view their cards one at a time. Regular players see the secret word; impostors see their role and, when enabled, a broad hint that does not reveal the answer.
4. Go around the group giving one-word clues. Do not say the secret word directly. Discuss suspicious clues, then vote as a group.
5. The host records the player with the most votes. If tied, the group gets one runoff vote. A second tie is a draw; roles and word are then revealed.
6. If a regular player is selected, the impostor team wins. If an impostor is selected, the impostor team gets one final team guess; a correct guess steals the win, and a wrong or skipped guess gives the win to the regular players.
7. Results end the round. The host can start another round with the same roster/settings or return to setup.

The final-guess rule is included because it appears in the selected reference listing. The plan makes it one team guess so the outcome stays clear when more than one impostor is selected. The app will explain this rule before play.

### Assumptions and boundaries

- One Android device is shared in person; online play, remote rooms, accounts, and server services are not needed.
- “Private” means a deliberate pass-and-play handoff. The app cannot prevent someone nearby from looking at the screen.
- The host’s group vote is manual. The app will not store ballots or infer a winner from hidden voting data.
- The initial word packs are bundled, curated, and available offline. No user-generated packs in the MVP.
- The app uses an original working identity and original UI copy and assets.

### Out of scope

Online multiplayer, accounts/cloud sync, ads or purchases, custom-pack editors, animated characters, sound/music, complex scoring or leaderboards, and elaborate motion effects.

### Acceptance criteria for the later implementation

- A native Java Android project builds and launches; the complete round works offline.
- Invalid player names, too few players, too many players, and invalid impostor counts receive clear feedback and cannot start a round.
- Role assignment produces exactly the configured number of impostors, at least two regular players, and no duplicate assignment.
- Category/prompt selection returns a prompt from the chosen pack and handles empty or missing packs clearly.
- The role handoff requires an explicit reveal and hide/pass action; the next player never sees the previous card left on screen.
- Discussion, voting, runoff, final-guess, draw, and result states have predictable transitions and cannot be advanced twice by a rapid repeated tap.
- The result supports replay or return to setup. Back navigation during an active round warns before discarding it.
- Vibration can be turned off, safely no-ops on unsupported devices, and requires no runtime permission prompt. Sound is absent; the no-op sound interface exists.
- Category data, game rules, screen logic, and persistence are kept in separate understandable components. Build/run instructions and test results are documented.

## 3. System architecture

### Platform baseline

- Native Android application written in Java; no Kotlin.
- Minimum SDK: API 23 (Android 6.0) as a broad baseline for older phones. Target SDK: API 36. Use compatibility-safe platform calls for vibration.
- Use a native Android `Activity` with focused screen-specific Java components. Use Android platform APIs and built-in `org.json` for bundled packs; no runtime AndroidX, network, database, image, or audio dependency. JUnit is test-only for domain checks.
- Store built-in packs in `assets/categories.json`. Store only the roster and small preferences in local preferences. The game session and role assignment stay in memory.

### Modules and responsibilities

| Layer | Components | Responsibility |
|---|---|---|
| UI / presentation | `MainActivity`; separate setup, options, reveal, round guide, vote, result, and settings screen components | Render state, collect actions, show validation/help, and keep private cards covered between turns. No rule calculation in view code. |
| Domain / game logic | `GameSession`, `GameRules`, `PlayerValidator`, `RoundFactory`, `RoleAssigner`, `VoteResolver`, `GameState` | Pure Java rules: roster validation, legal counts, prompt/role creation, outcome calculation, and guarded state transitions. Independently testable. |
| Data | `CategoryRepository`, `PreferencesStore`, bundled `categories.json` | Read packs and persist the small set of local preferences/roster data. No remote calls. |
| Platform services | `VibrationFeedback`; `SoundService` + `NoOpSoundService` | Optional vibration through Android APIs with setting/device checks. Sound remains a placeholder with no playback. |

### Data flow

1. A screen component sends a typed action to the session/controller.
2. Domain logic validates the action, updates the current state, and returns a new state/result.
3. The UI renders that state and enables only actions legal at that stage.
4. Domain logic asks the category repository for pack data; the preferences store is used only for roster/settings.
5. Vibration feedback is invoked only for enabled events. No gameplay data leaves the device.

### Round states

`SETUP → OPTIONS → DEALING → CLUES → DISCUSSION → VOTE → (RUNOFF if tied) → FINAL_GUESS if an impostor was selected → RESULTS → NEW ROUND or SETUP`

Leaving or restarting from an active state asks for confirmation. Empty packs, invalid options, unsupported vibration, and a second runoff tie have explicit paths rather than silent failures.

## 4. Implementation sequence

1. Confirm the rules, vote flow, and screen map in this blueprint.
2. Create the Java Android project and build configuration.
3. Implement pure-Java domain classes and checks for roster validation, role assignment, legal impostor counts, prompt selection, and state transitions.
4. Add repository/preferences and wire the separate Android screens to the domain state.
5. Add private handoff behavior, accessibility and empty/error states, vibration setting, and the no-op sound service.
6. Build and run available checks; fix failures and document Android Studio/build/device requirements and remaining limitations.

## 5. Initial verification plan

The later build should run unit checks for name validation, impostor bounds, exact role counts, selected-category prompts, tied votes, final-guess outcomes, and invalid/repeated state transitions. It should also build the Android app and manually walk one full round on an emulator or device, including back navigation, offline launch, vibration off/on, and a missing/empty category case. No implementation or verification has been performed at this planning stage.
