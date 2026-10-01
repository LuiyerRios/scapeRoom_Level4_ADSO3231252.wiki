# 📋 User Stories (Level 4: The Encrypted Terminal)

**Project K-9 • NEXUS-9 • Escape Room**  
SENA CDITI — ADSO • Group 4 (Level 4)

| Attribute | Value |
|---|---|
| Level / Scene | Level 4 — The Encrypted Terminal (`Nivel04`) |
| Input | Key 3 (Level 3 completed) |
| Output | Key 4 → `Nivel05` |
| Team | Luiyer Gamaliel (Leader) • Karen Herrera • Jhoan Sebastián Marín • Johan Esteban Lemus |

---

## Backlog Summary

| HISTORY | DESCRIPTION | RESPONSIBLE |
|---|---|---|
| [HU-N4-01](#hu-n4-01---dark-room--level-start) | Dark Room & Level Start | @LuiyerRiosB_30 |
| [HU-N4-02](#hu-n4-02---locked-terminal) | Locked Terminal View | @KarenHerrera |
| [HU-N4-03](#hu-n4-03---puzzle-1-binary-message) | Puzzle 1: Binary Message (ASCII) | @JhoanMarin |
| [HU-N4-04](#hu-n4-04---puzzle-2-caesar-cipher) | Puzzle 2: Caesar Cipher (`NWPC`) | @JohanLemus |
| [HU-N4-05](#hu-n4-05---incorrect-password--attempt-counter) | Incorrect Password & Attempt Counter | @LuiyerRiosB_30 |
| [HU-N4-06](#hu-n4-06---access-granted-key-4--transition) | Access Granted, Key 4 & Transition | @KarenHerrera |

---

## User Stories Detail

---

### HU-N4-01 - Dark Room & Level Start

| Name | Dark Room & Level Start |
|---|---|
| **Users History** | HU-N4-01 |
| **Description** | As a player, I want to view the dark room with the glowing terminal and blinking prompt so that I can orient myself and interact with the first element of the level. |
| **Acceptance criteria** | - The scene loads displaying a dark room with Luna, a locked exit door on the right showing a red light, and a wall prompt stating `ACCESS DENIED / ENTER PASSWORD`.<br>- A dialogue box displays: `[SISTEMA] La sala está a oscuras. Solo una terminal ilumina el lugar.`<br>- When Luna approaches the terminal and gets within range, the blinking prompt `Toca la terminal` becomes active and enabled.<br>- Player movement bounds prevent passing through walls or sealed doors. |
| **Error cases** | - **User:** If the player taps the screen outside the terminal range, the game should prevent interaction and maintain current position.<br>- **System:** If Level 3 status is not completed (`Key 3` missing), the system must block scene loading and return to main menu with: "Previous level required." |
| **Mockups** | ![Mockup 1](url_of_mockup_1.png) |
| **Autor** | @LuiyerRiosB_30 |

#### Review

| Criterion | Comment |
|---|---|
| Complete | |
| Consistent | |
| Negotiable | |
| Valuable | |
| Esteemed | |
| Small | |
| Testable | |

---

### HU-N4-02 - Locked Terminal

| Name | Locked Terminal View |
|---|---|
| **Users History** | HU-N4-02 |
| **Description** | As a player, I want to open the enlarged view of the locked terminal so that I can identify the input structure required to enter the password. |
| **Acceptance criteria** | - Tapping `Toca la terminal` opens an enlarged terminal overlay.<br>- The terminal displays header `TERMINAL` and path `> NEXUS-9 // SECTOR 4`.<br>- Displays a red status box with `ACCESS DENIED` and label `ENTER PASSWORD:`.<br>- Renders 4 empty input slots ready for user input.<br>- Includes a close/back button to return to the room view without losing puzzle progress. |
| **Error cases** | - **User:** Tapping outside active terminal buttons should not trigger accidental scene exits.<br>- **System:** If UI rendering fails during modal open, auto-retry rendering or fall back gracefully to main room view. |
| **Mockups** | ![Mockup 2](url_of_mockup_2.png) |
| **Autor** | @KarenHerrera |

#### Review

| Criterion | Comment |
|---|---|
| Complete | |
| Consistent | |
| Negotiable | |
| Valuable | |
| Esteemed | |
| Small | |
| Testable | |

---

### HU-N4-03 - Puzzle 1: Binary Message

| Name | Puzzle 1: Binary Message |
|---|---|
| **Users History** | HU-N4-03 |
| **Description** | As a player, I want to solve the first puzzle by converting binary ASCII code to text so that I can obtain the first part of the password ("LUNA"). |
| **Acceptance criteria** | - Screen displays step title `MENSAJE INTERCEPTADO · 1/3`.<br>- Shows binary string: `01001100 01010101 01001110 01000001`.<br>- Displays 4 answer boxes and hint: `CADA 8 BITS = 1 LETRA (ASCII)`.<br>- Validates string input `LUNA` (case-insensitive).<br>- Success automatically unlocks and transitions to step 2/3 (Caesar Cipher). |
| **Error cases** | - **User:** If input is incorrect, trigger red error feedback `ACCESS DENIED` and clear input fields.<br>- **System:** If character length exceeds 4 letters, prevent further input and highlight extra characters. |
| **Mockups** | ![Mockup 3](url_of_mockup_3.png) |
| **Autor** | @JhoanMarin |

#### Review

| Criterion | Comment |
|---|---|
| Complete | |
| Consistent | |
| Negotiable | |
| Valuable | |
| Esteemed | |
| Small | |
| Testable | |

---

### HU-N4-04 - Puzzle 2: Caesar Cipher

| Name | Puzzle 2: Caesar Cipher |
|---|---|
| **Users History** | HU-N4-04 |
| **Description** | As a player, I want to decode the ciphertext by applying the letter shift so that I can confirm the keyword ("LUNA"). |
| **Acceptance criteria** | - Screen displays step title `MENSAJE CIFRADO · 2/3`.<br>- Shows top character boxes: `[N] [W] [P] [C]`.<br>- Displays shift indicators: `↓-2 ↓-2 ↓-2 ↓-2`.<br>- Highlights clue box: `PISTA: RETROCEDE DOS POSICIONES`.<br>- Inputting correct shifted characters reveals `LUNA` and advances to final password stage. |
| **Error cases** | - **User:** Attempting to open Puzzle 2 without completing Puzzle 1 keeps step 2 locked.<br>- **User:** Entering incorrect shift letters shows error prompt and resets letter positions. |
| **Mockups** | ![Mockup 4](url_of_mockup_4.png) |
| **Autor** | @JohanLemus |

#### Review

| Criterion | Comment |
|---|---|
| Complete | |
| Consistent | |
| Negotiable | |
| Valuable | |
| Esteemed | |
| Small | |
| Testable | |

---

### HU-N4-05 - Incorrect Password & Attempt Counter

| Name | Incorrect Password & Attempt Counter |
|---|---|
| **Users History** | HU-N4-05 |
| **Description** | As a player, I want to input the combination of the word plus the sector number and view error feedback so that I can correct failed attempts using dynamic hints. |
| **Acceptance criteria** | - Final stage displays equation prompt `LUNA + 4`.<br>- Virtual touch keys `[L] [U] [N] [A] [5] [X]` allow typing and deleting input.<br>- Submitting an incorrect code (e.g., `LUNA5`) displays red warning `ACCESS DENIED · INTENTO 2`.<br>- Displays dynamic contextual hint: `PISTA: UNE LA PALABRA CON EL NÚMERO DEL SECTOR`. |
| **Error cases** | - **User:** Submitting an empty password field does not increment the failed attempt counter.<br>- **System:** If attempt count increases, ensure global timer continues running without freezing. |
| **Mockups** | ![Mockup 5](url_of_mockup_5.png) |
| **Autor** | @LuiyerRiosB_30 |

#### Review

| Criterion | Comment |
|---|---|
| Complete | |
| Consistent | |
| Negotiable | |
| Valuable | |
| Esteemed | |
| Small | |
| Testable | |

---

### HU-N4-06 - Access Granted, Key 4 & Transition

| Name | Access Granted, Key 4 & Transition |
|---|---|
| **Users History** | HU-N4-06 |
| **Description** | As a player, I want to see success confirmation, collect Key 4, and autosave game state so that I can complete Level 4 and transition to Level 5. |
| **Acceptance criteria** | - Entering `LUNA4` triggers green success banner `ACCESS GRANTED` and header `ACCESO AL NÚCLEO AUTORIZADO`.<br>- Displays floating animation for golden `LLAVE 4` and turns on room lights.<br>- The exit door opens and unlocks.<br>- Smart Autosave executes local storage save and displays `✓ PROGRESO GUARDADO` in bottom left.<br>- Enables navigation button `→ NIVEL 5` to load scene `Nivel05`. |
| **Error cases** | - **System:** If local autosave fails due to storage error, system retries automatically in background without blocking transition to Level 5. |
| **Mockups** | ![Mockup 6](url_of_mockup_6.png) |
| **Autor** | @KarenHerrera |

#### Review

| Criterion | Comment |
|---|---|
| Complete | |
| Consistent | |
| Negotiable | |
| Valuable | |
| Esteemed | |
| Small | |
| Testable | |

---

## Definition of Done (DoD)

A user story is considered complete when:
- [ ] Visual layout and UI text match the corresponding mockup screen (Mockups 1 through 6).
- [ ] Functionality is verified on mobile Android platform target.
- [ ] Feature branch code is merged into `develop` via an approved Pull Request.