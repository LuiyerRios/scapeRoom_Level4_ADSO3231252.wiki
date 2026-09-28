# Project K-9: NEXUS-9 Escape Room (Level 4 - The Encrypted Terminal)

Welcome to the official technical Wiki for **Group 4 - Level 4: The Encrypted Terminal**, part of the **Project K-9 NEXUS-9 Escape Room** initiative.

This repository hosts the mobile and web application module for **Level 4**, built cross-platform using **Dart & Flutter**.

---

## Project Overview

**Project K-9 NEXUS-9** is an interactive Escape Room video game designed for Web, Android, and iOS.

### Narrative Background
Luna, a Jack Russell Terrier, wakes up trapped inside a secret laboratory named **NEXUS-9**. The facility has entered emergency lockdown mode, and all exits are sealed. To escape, Luna must navigate sequentially through **6 connected sectors**, solving puzzles, collecting security keys, and overriding system locks.

---

## Key Technical Decision: Flutter & Dart Migration

* **Framework Shift:** The project was initially planned in Unity; however, the technical architecture was updated to leverage **Flutter & Dart** for cross-platform performance (Android, iOS, and Web) and responsive UI rendering.
* **Architecture Pattern:** Clean Code with modular widget components, state management for timer and puzzle state, and local persistence for idle autosave functionality.
* **Accessibility Support:** Designed to accommodate users with visual or hearing impairments, supporting high contrast, audio-visual feedback, and intuitive controls.

---

## Group 4 Identification & Scope

* **Course / Section:** ADSO - Ficha 3231252 (SENA - CDITI)
* **Group:** Group 4 (Level 4)
* **Team Members (5 Integrants):**
  1. **Luiyer Gamaliel Ríos Blanco** (Scrum Master / Technical Leader)
  2. **Karen Herrera** (Developer)
  3. **Jhoan Sebastián Marín** (Developer)
  4. **Johan Esteban Lemus** (Developer)
  5. **Johan Sebastian Almario** (Developer)

---

## Level 4 Specification: "The Encrypted Terminal"

In Level 4, Luna arrives in a dark room where a single security terminal illuminates the space displaying: `ACCESS DENIED — ENTER PASSWORD`.

* **Primary Objective:** Solve binary and cryptographic puzzles to decrypt the password and obtain **KEY 4**, granting access to Level 5 (The NEXUS Core).
* **Core Puzzles:**
  1. **Binary Decryption:** Convert `01001100 01010101 01001110 01000001` to text (`LUNA`).
  2. **Caesar Cipher:** Shift string `NWPC` back two positions (`LUNA`).
  3. **Terminal Password Entry:** Validate combined key `LUNA + 4` -> `LUNA4`.
* **Level Reward:** **KEY 4** + Access Granted status (`ACCESO AL NÚCLEO AUTORIZADO`).
* **Handoff to Level 5:** State update, **KEY 4** unlocked, Smart Autosave execution, and transition trigger to `Nivel05`.

---

## Global Game Rules & Features

| Feature | Description |
| :--- | :--- |
| **Linear Progression** | Strict order: $1 \rightarrow 2 \rightarrow 3 \rightarrow \mathbf{4} \rightarrow 5 \rightarrow 6$. No level skipping allowed. |
| **Difficulty Modes** | **Easy** (90 mins, detailed hints), **Normal** (60 mins, limited hints), **Hard** (40 mins, minimal hints). |
| **Countdown Timer** | Global countdown timer visible during gameplay. |
| **Smart Autosave** | Automatically saves player progress when idle or upon level completion. |
| **No Checkpoints** | If the countdown reaches zero, the player must restart from the beginning. |

---

##  Wiki Navigation

- [User Stories (Level 4)](./User-Stories)
- [System Architecture & Folder Structure](./Architecture)
- [Git Workflow & Branching Guidelines](./Git-Workflow)
- [UI/UX Mockups & Accessibility Guidelines](./Mockups)
