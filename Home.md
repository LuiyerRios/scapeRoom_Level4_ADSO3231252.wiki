# 🐾 Project K-9: NEXUS-9 Escape Room (Level 4 - The Encrypted Terminal)

Welcome to the official technical Wiki for **Group 4 - Level 4: The Encrypted Terminal**, part of the **Project K-9 NEXUS-9 Escape Room** initiative[cite: 5].

This repository hosts the mobile and web application module for **Level 4**, built cross-platform using **Dart & Flutter**[cite: 1, 5].

---

## 📌 Project Overview

**Project K-9 NEXUS-9** is an interactive Escape Room video game designed for Web, Android, and iOS[cite: 1, 5].

### 🐕 Narrative Background
Luna, a Jack Russell Terrier, wakes up trapped inside a secret laboratory named **NEXUS-9**[cite: 1, 5]. The facility has entered emergency lockdown mode, and all exits are sealed[cite: 5]. To escape, Luna must navigate sequentially through **6 connected sectors**, solving puzzles, collecting security keys, and overriding system locks[cite: 5].

---

## ⚙️ Key Technical Decision: Flutter & Dart Migration

* **Framework Shift:** The project was initially planned in Unity; however, the technical architecture was updated to leverage **Flutter & Dart** for cross-platform performance (Android, iOS, and Web) and responsive UI rendering[cite: 1, 5].
* **Architecture Pattern:** Clean Code with modular widget components, state management for timer and puzzle state, and local persistence for idle autosave functionality[cite: 1, 5].
* **Accessibility Support:** Designed to accommodate users with visual or hearing impairments, supporting high contrast, audio-visual feedback, and intuitive controls[cite: 1, 5].

---

## 👥 Group 4 Identification & Scope

* **Course / Section:** ADSO - Ficha 3231252 (SENA - CDITI)[cite: 1, 5]
* **Group:** Group 4 (Level 4)[cite: 1, 5]
* **Team Members (5 Integrants):**
  1. **Luiyer Gamaliel Ríos Blanco** (Scrum Master / Technical Leader)[cite: 1, 5]
  2. **Karen Herrera** (Developer)[cite: 1, 5]
  3. **Jhoan Sebastián Marín** (Developer)[cite: 1, 5]
  4. **Johan Esteban Lemus** (Developer)[cite: 1, 5]
  5. **Johan Sebastian Almario** (Developer)[cite: 5]

---

## 💻 Level 4 Specification: "The Encrypted Terminal"

In Level 4, Luna arrives in a dark room where a single security terminal illuminates the space displaying: `ACCESS DENIED — ENTER PASSWORD`[cite: 5].

* **Primary Objective:** Solve binary and cryptographic puzzles to decrypt the password and obtain **KEY 4**, granting access to Level 5 (The NEXUS Core)[cite: 5].
* **Core Puzzles:**
  1. **Binary Decryption:** Convert `01001100 01010101 01001110 01000001` to text (`LUNA`)[cite: 5].
  2. **Caesar Cipher:** Shift string `NWPC` back two positions (`LUNA`)[cite: 5].
  3. **Terminal Password Entry:** Validate combined key `LUNA + 4` -> `LUNA4`[cite: 5].
* **Level Reward:** **KEY 4** + Access Granted status (`ACCESO AL NÚCLEO AUTORIZADO`)[cite: 5].
* **Handoff to Level 5:** State update, **KEY 4** unlocked, Smart Autosave execution, and transition trigger to `Nivel05`[cite: 5].

---

## 🎮 Global Game Rules & Features

| Feature | Description |
| :--- | :--- |
| **Linear Progression** | Strict order: $1 \rightarrow 2 \rightarrow 3 \rightarrow \mathbf{4} \rightarrow 5 \rightarrow 6$. No level skipping allowed[cite: 5]. |
| **Difficulty Modes** | **Easy** (90 mins, detailed hints), **Normal** (60 mins, limited hints), **Hard** (40 mins, minimal hints)[cite: 5]. |
| **Countdown Timer** | Global countdown timer visible during gameplay[cite: 5]. |
| **Smart Autosave** | Automatically saves player progress when idle or upon level completion[cite: 1, 5]. |
| **No Checkpoints** | If the countdown reaches zero, the player must restart from the beginning[cite: 1]. |

---

## 🗺️ Wiki Navigation

- [User Stories (Level 4)](./User-Stories)
- [System Architecture & Folder Structure](./Architecture)
- [Git Workflow & Branching Guidelines](./Git-Workflow)
- [UI/UX Mockups & Accessibility Guidelines](./Mockups)
