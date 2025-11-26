System Design

This section explains the architectural decisions, design patterns, and SOLID principles used in the Jeopardy Game.

🏛 Architecture Overview

 The system consists of:

 * Game — controls flow and player turns

 * JeopardyBoard — holds categories and questions

 * Category — holds question sets

 * Question — individual multiple-choice questions

 * Loader Interface — abstract loader

 * CSV/JSON/XML Loader — concrete parsing strategies

 * ScoreManager — calculates scores

 * EventLog — logs structured CSV events

 * ReportGenerator — produces summary report

 * GameEvent — represents a single logged event

Class diagram image showing relationships:

<img width="1328" height="838" alt="image" src="https://github.com/user-attachments/assets/7afabae1-d5cc-438d-bed5-46a8822ff1da" />

🧩 Design Patterns Used

The project uses three major design patterns.

1. Strategy Pattern — File Loading

>    Used in: CSVLoader, JSONLoader, XMLLoader

>    Why: Different file formats require different parsing logic. Using Strategy allows switching loaders at runtime based on file extension.

>    Benefit: The Game class remains unchanged even if new formats are added.

2. Factory Pattern — LoaderFactory

> Used for: Selecting which loader to use.

> Given the file extension, the factory returns:

>     Loader loader = LoaderFactory.create(filePath);

> Benefit: Centralizes decision-making and keeps Game clean.

3. Observer Pattern — Logging System

> Used for: EventLog. Each time the game changes state (start, file load, question answer, score update), a GameEvent is created and sent to EventLog.

> Benefit: Gameplay is decoupled from logging.


🧭 SOLID Principles

S — Single Responsibility
   Every class has one clear task.
   E.g., ScoreManager only manages scores.

O — Open/Closed
   Loaders can be added without modifying Game.
   Report formats (txt/pdf/docx) can be added by extending ReportGenerator.

L — Liskov Substitution
   All loaders (CSV/JSON/XML) can replace each other because they implement the same interface.

I — Interface Segregation
   Interfaces (Loader, ReportGenerator) contain only necessary methods.
   No class is forced to implement unused functionality.

D — Dependency Inversion
   Game depends on the Loader interface, not concrete loaders.
   This makes Game more reusable and testable.

🔗 Navigation

[Class Diagram](Class-Diagram)

[Implementation Details](Implementation-Details)