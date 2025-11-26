Class Diagram

Below is the UML representation of the system architecture.

<img width="1328" height="838" alt="image" src="https://github.com/user-attachments/assets/e6b2ed00-00fe-4dde-9857-763b952145cb" />

Class Responsibilities (Summary)

Game

* Controls gameplay flow and turn rotation.

Player

* Stores player name, ID, and score.

JeopardyBoard

* Holds categories and retrieves questions.

Category

* Stores questions for each category.

Question

* Stores question text, options, answer, and used-status.

Loader Interface

* Abstract contract for all loaders.

CSVLoader / JSONLoader / XMLLoader

* Parse files and build a JeopardyBoard.

ScoreManager

* Adds or subtracts player scores.

EventLog

* Logs events to CSV.

ReportGenerator

* Creates the final summary report.

🔗 Navigation

[Design](Design)

[Implementation Details](Implementation-Details)