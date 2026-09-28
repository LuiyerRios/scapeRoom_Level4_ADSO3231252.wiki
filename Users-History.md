# 📋 User Stories (Level 4: The Encrypted Terminal) 

**Project K-9 • NEXUS-9 • Escape Room**
SENA CDITI — ADSO • Group 4 (Level 4)

| Attribute | Value |
|---|---|
| Level / Scene | Level 4 — The Encrypted Terminal (`Nivel04`)|
| Input | Key 3 (Level 3 completed)|
| Output | Key 4 → `Nivel05`|
| Team | Luiyer Gamaliel (Leader) • Karen Herrera • Jhoan Sebastián Marín • Johan Esteban Lemus |

---

## Backlog Summary by Mockup

| ID | Story / Screen | Priority | Pts | 
|---|---|---|---|
| **HU-N4-01** | Dark Room & Level Start | High | 3 |
| **HU-N4-02** | Locked Terminal (`ACCESS DENIED`) | High | 3 |
| **HU-N4-03** | Puzzle 1: Binary Message (ASCII) | High | 5 |
| **HU-N4-04** | Puzzle 2: Caesar Cipher (`NWPC`) | High | 5 |
| **HU-N4-05** | Incorrect Password & Attempt Counter | High | 3 |
| **HU-N4-06** | Access Granted, Key 4 & Transition | High | 3 |

***

## User Stories Detail

### 🟢 HU-N4-01 — Dark Room & Level Start (Mockup 1)

**As a** player  
**I want to** view the dark room with the glowing terminal and blinking prompt  
**So that** I can orient myself and interact with the first element of the level.

* **Priority:** High | **Story Points:** 3 | 

**Acceptance Criteria (BDD):**
1. **Given** Level 4 is loaded, **when** the player observes the screen, **then** the dark room displays Luna, a locked exit door on the right with a red light, the wall prompt `ACCESS DENIED / ENTER PASSWORD`, and the dialogue box `[SISTEMA] La sala está a oscuras. Solo una terminal ilumina el lugar.`
2. **Given** Luna stands near the terminal, **when** within interaction range, **then** the blinking prompt `Toca la terminal` becomes enabled.

image mockup
***

### 🟢 HU-N4-02 — Locked Terminal 

**As a** player  
**I want to** open the enlarged view of the locked terminal  
**So that** I can identify the input structure required to enter the password.

* **Priority:** High | **Story Points:** 3 | 

**Acceptance Criteria (BDD):**
1. **Given** the player clicks `Toca la terminal`, **when** the interface switches, **then** the enlarged terminal screen displays the header `TERMINAL`, the path `> NEXUS-9 // SECTOR 4`, the red notice `ACCESS DENIED`, the label `ENTER PASSWORD:`, and 4 empty input slots.

image mockup

***

### 🟢 HU-N4-03 — Puzzle 1: Binary Message 

**As a** player  
**I want to** solve the first puzzle by converting binary ASCII code to text  
**So that** I can obtain the first part of the password ("LUNA").

* **Priority:** High | **Story Points:** 5 | 

**Acceptance Criteria (BDD):**
1. **Given** the first puzzle opens, **when** the screen displays, **then** it shows the title `MENSAJE INTERCEPTADO · 1/3`, the binary bytes `01001100  01010101  01001110  01000001`, 4 answer boxes, the bottom hint `CADA 8 BITS = 1 LETRA (ASCII)`, and the hint button `[?]`.
2. **Given** the player inputs `LUNA`, **when** confirming the answer, **then** the puzzle marks as solved and enables step 2/3.

image mockup
***

### 🟢 HU-N4-04 — Puzzle 2: Caesar Cipher

**As a** player  
**I want to** decode the ciphertext by applying the letter shift  
**So that** I can confirm the keyword ("LUNA").

* **Priority:** High | **Story Points:** 5 | 

**Acceptance Criteria (BDD):**
1. **Given** step 1 is completed, **when** step 2 loads, **then** the screen displays `MENSAJE CIFRADO · 2/3`, the top character boxes `[N] [W] [P] [C]`, the shift indicators `↓-2  ↓-2  ↓-2  ↓-2`, the highlighted clue box `PISTA: RETROCEDE DOS POSICIONES`, and the input boxes showing revealed letters (e.g., `L`, `U`).
2. **Given** the player completes the sequence `LUNA`, **when** confirming, **then** the terminal advances to the final password screen.

image mockup

***

### 🟢 HU-N4-05 — Incorrect Password & Attempt Counter

**As a** player  
**I want to** input the combination of the word plus the sector number and view error feedback  
**So that** I can correct failed attempts using dynamic hints.

* **Priority:** High | **Story Points:** 3 |

**Acceptance Criteria (BDD):**
1. **Given** the final step `LUNA + 4` loads, **when** the player uses the interactive buttons `[L] [U] [N] [A] [5] [X]`, **then** the selected characters are registered in the input field.
2. **Given** the player inputs an incorrect code (e.g., `LUNA5`), **when** validating, **then** the terminal displays in red `ACCESS DENIED · INTENTO 2` and displays the hint: `PISTA: UNE LA PALABRA CON EL NÚMERO DEL SECTOR`.

image mockup

---

### 🟢 HU-N4-06 — Access Granted, Key 4 & Transition 

**As a** player  
**I want to** see success confirmation, collect Key 4, and autosave game state  
**So that** I can complete Level 4 and transition to Level 5.

* **Priority:** High | **Story Points:** 3 | 

**Acceptance Criteria (BDD):**
1. **Given** the player enters `LUNA4`, **when** confirmed, **then** the green prompt `ACCESS GRANTED` appears along with the centered banner `ACCESO AL NÚCLEO AUTORIZADO`, the floating animation of golden `LLAVE 4`, room lights turning on, and the exit door opening.
2. **Given** the reward is granted, **when** confirmation displays, **then** Smart Autosave executes displaying `✓ PROGRESO GUARDADO` in the bottom left, and the `→ NIVEL 5` button enables for level transition.

image mockup

***

## Definition of Done (DoD)

A user story is considered complete when:
- [ ] Visual layout and UI text match the corresponding mockup screen (Mockups 1 through 6).
- [ ] Functionality is verified across both Web (Chrome) and Android platforms.
- [ ] Feature branch code is merged into `develop` via an approved Pull Request.