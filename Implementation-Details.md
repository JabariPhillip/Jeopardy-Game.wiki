Implementation Details

This page explains how to run the game, required files, and how reports/logs are generated.

💻 How to Run the Game
Option 1 — From IDE (VS Code)

1.  Open project folder

1.  Open Main.java

1.  Click Run

Option 2 — Using Maven

    mvn compile
    mvn exec:java -Dexec.mainClass="Main"

📁 Project Structure (Maven)

    src/
     ├── main/java/
     │     ├── game/
     │     ├── loaders/
     │     ├── logging/
     │     ├── reports/
     │     └── model/
     ├── test/java/
     ├── resources/
     pom.xml

📄 Supported File Formats

CSV Example:
[sample_game_CSV.csv](https://github.com/user-attachments/files/23780319/sample_game_CSV.csv)


JSON Example:
[sample_game_JSON.json](https://github.com/user-attachments/files/23779969/sample_game_JSON.json)

XML Example:
[sample_game_XML.xml](https://github.com/user-attachments/files/23780308/sample_game_XML.xml)




🧪 Validation & Error Handling

* Invalid category → reprompt

* Invalid answer → error message

* Used question → forbidden

* Bad file format → loader returns null

* Logging failures handled gracefully

📊 Output Files
1. Game Report

Files can be: .txt, .pdf, .docx, 

Shows:

* Final leaderboard

* Every question answered

* Player performance

<img width="975" height="763" alt="image" src="https://github.com/user-attachments/assets/6a80142c-1822-452a-9779-39918ecd8cb2" />


2. Process Mining Log

game_event_log.csv

Columns required:

| Case_ID | Player_ID | Activity | Timestamp | Category | Question_Value | Player_Answer | Result | Final_Score |

<img width="975" height="522" alt="image" src="https://github.com/user-attachments/assets/d2e0b619-18fe-43df-97c6-36c7965dbcff" />


🔗 Navigation

[Testing & Results](Testing-&-Results)