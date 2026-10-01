#  Technical Diagrams, Architecture, and Roadmap (Level 4)

This section compiles the diagrams for **Level 4: The Encrypted Terminal** within the **Flutter & Dart** architecture, as well as the project roadmap.

---

## 1. General Architecture Diagram

This diagram describes how the Level 4 module connects to global state management, local storage, and the user interface in Flutter.
<img width="1262" height="1071" alt="arquitectura_nivel04 drawio 0" src="https://github.com/user-attachments/assets/4407100d-c681-4002-ab8b-a5240b7490bb" />



***

## 2. Class diagram.

This UML class diagram models the object-oriented architecture in Flutter/Dart for Level 4: The Encrypted Terminal, structured as a module within the game's mobile monolithic application. It illustrates the integration between the touch user interface across the 6 mockups (Nivel04Screen, virtual keyboard, and hint panel), the internal level controller (Nivel04Controller) containing the three puzzle validation modules (PuzzleBinario, PuzzleCesar, and PuzzleContrasena), and the local persistence service (SmartAutosaveManager) responsible for saving Key 4 and game progress directly on the mobile device.  

<img width="1816" height="960" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/9745709c-7b1e-44ce-a5b5-f5e13f9c75a2" />

 
## 3. Component Diagram - Level 4: The Encrypted Terminal


<img width="892" height="502" alt="Diagrama de componentes (1)" src="https://github.com/user-attachments/assets/2d20a6c3-e863-4924-9b1d-ad7af7085550" />

***
## 4. Deployment diagram - Level 4
This diagram outlines the cross-platform deployment workflow for NEXUS-9 (Level 4) on Android and iOS devices. The source environment is a Windows developer PC containing the Flutter/Dart code, the Flutter SDK, and Android Studio; from here, the .apk executable is generated and installed directly onto Android phones, while the code is pushed via Git to the Apple environment. The iOS build environment running on Mac hardware receives the code via Git and processes the build to generate the .ipa installer. The target devices are Android phones and iPhones, which run the respective apps (.apk and .ipa) and utilize independent local storage to save game progress.

<img width="862" height="522" alt="Deployment diagram_level 04 drawio" src="https://github.com/user-attachments/assets/8d60b9e7-bb58-49ca-8c26-4520ca46aed2" />

***

## 5. Roadmap

Here is the activity diagram, which shows the dates that have been set for carrying out the previously specified workflow. 

<img width="1342" height="376" alt="Captura de pantalla 2026-10-01 105626" src="https://github.com/user-attachments/assets/a7e3df73-6916-4d92-9e33-fcca4a3ebb67" />

