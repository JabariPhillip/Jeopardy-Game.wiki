Project Introduction

Welcome to the documentation for our Multi-Player Jeopardy Game, developed as part of the COMP 3607 – Object-Oriented Programming II group project.

This project demonstrates our ability to apply Object-Oriented Design, SOLID principles, design patterns, file I/O, process mining logging, and JUnit testing in a full Java application.


🎯 Project Objectives

The project aims to:

  1. Implement a turn-based Jeopardy game for 1–4 players

  2. Load game data from CSV, JSON, or XML

  3. Allow players to choose categories and point values

  4. Present multiple-choice questions and evaluate correctness

  5. Track scores and prevent reused questions

  6. Generate:
     a) A summary report (txt/pdf/docx)
     b) A process mining log (CSV)

  7. Apply ≥ 3 design patterns

  8. Apply all 5 SOLID principles

  9. Implement a comprehensive JUnit test suite

  10. Follow Maven structure and maintain clean, modular code

🔎 Project Scope

  In-Scope Features

*  Multi-player support (1–4 players)
*  Records player names
*  Turn-based gameplay
*  Category + point selection
*  Multiple-choice question handling
*  Score updating
*  Question removal after use
*  Game end detection
*  Summary report generation
*  Process mining event log creation
*  Error handling and input validation

📄 Game Flow Summary

1. Load File Format - Players choose CSV, JSON, XML, or a custom file path.

<img width="975" height="522" alt="image" src="https://github.com/user-attachments/assets/84c36efa-07cf-4d82-9fbd-23b2853f7d75" />


2. Register Players - User enters the number of players (1–4) and their names.
<img width="496" height="351" alt="image" src="https://github.com/user-attachments/assets/c088c44a-f132-4ef7-a02b-51a1fbb6564d" />

<img width="522" height="99" alt="image" src="https://github.com/user-attachments/assets/34e0209c-14ef-45d8-a2c5-972960370cc0" />

3. Gameplay Begins - The question board is displayed showing remaining categories and point values.

<img width="669" height="411" alt="image" src="https://github.com/user-attachments/assets/74360728-adfe-4388-98a1-055e8b9b51f8" />

4. Player Turn - Player selects a category, then selects a point value. The question and options (A–D) appear.

<img width="741" height="348" alt="image" src="https://github.com/user-attachments/assets/e91644b8-c24a-45b5-ac43-5a09e340cc1f" />

<img width="945" height="293" alt="image" src="https://github.com/user-attachments/assets/89c94cd8-c236-4edb-93e9-9b335ade2212" />

5. Answer Evaluation - 
   Correct → score increases
   Incorrect → no points added
   Question becomes “used”

<img width="975" height="214" alt="image" src="https://github.com/user-attachments/assets/b1c6a784-7805-4a26-bb3e-1cebdd72cf2b" />

<img width="946" height="338" alt="image" src="https://github.com/user-attachments/assets/85d12c83-cde0-4bdc-9d6b-0f0fd63d627a" />


6. Continue Until No Questions Remain - Once all questions are used, the game ends.
<img width="975" height="524" alt="image" src="https://github.com/user-attachments/assets/67a9a356-087b-4275-97fc-2861b851f41b" />
<img width="975" height="524" alt="image" src="https://github.com/user-attachments/assets/cb8c56fc-d78c-4101-b84d-4c1885561ebc" />

7. Report & Log Generated

   Two files are created:
      1. game_report.txt/pdf/docx
      2. game_event_log.csv

The folder showing both files generated.

<img width="884" height="351" alt="image" src="https://github.com/user-attachments/assets/29d1de04-506e-4679-bd34-26317d63a930" />

Opening the CSV log to show timestamps + events.
<img width="975" height="763" alt="image" src="https://github.com/user-attachments/assets/608e04b1-4e5a-421f-b848-f30bb0548754" />
<img width="975" height="522" alt="image" src="https://github.com/user-attachments/assets/61196755-6c80-4c97-82dd-d107a2cc91ab" />


🧑‍🤝‍🧑 Group Members

    Jabari Phillip — 816034868
    Adisa Gwindi — 816049008

🔗 Navigation

[Design](Design)

[Class Diagram](Class Diagram)

[Implementation Details](Implementation Details)

[Testing & Results](Testing & Results)


