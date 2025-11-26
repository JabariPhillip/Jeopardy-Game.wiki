Testing & Results

JUnit 5 was used to test all major components.

This test summary provides the process and results acquired from testing the Multi-Player Jeopardy Game implemented through Java. Testing allowed us to ensure expectations of the program were maintained such as correctness, reliability, file loading, validations via inputs, event logging and scoring to name a few. 
The framework used to carry out said tests was Junit 5. 
Files located in the test folder:-
* CVSLoaderTest.java
* JSONLoaderTest.java
* XMLLoaderTest.java
* EventLogTest.java
* GameTest.java
* JoepardyBoardTest.java
* LoggerToolTest.java
* ReportGeneratorTest.java
* ScoreManagerTest.java

The Question class was tested to check for correctness, validation via answer matching, null handling and tracking of used questions/point values. The test specifically ensures the correct format is entered when answering and also no reuse of questions.


🧪 Test Areas Covered


The CSVLoader Test 
* Create temp. CSV files to store data simulating real-life input.
* Ensured successful parsing of a CSV into the Jeopardy Board.
* This test ensures correct parsing and correct behaviour to avoid errors.

The JSONLoader Test 
* Read from temp. JSON file.
* Ensured successful parsing of a JSON Array representing questions.
* Generate a board with categories and questions valid to the game.
* This test exists to ensure compatibility with the JSON question set provided by my lecturer.

The XMLLoader Test 
* Returning a non-null, non-empty board(with actual questions, categories etc)
* ensured successful parsing of XML question items.
* This test exists to ensure proper parsing and extraction of correct information.

JeopardyBoard Test
* Select Category by name(case-insensitive)
* Getting questions from the board.
* Checking questions on the board (Used/unused)
* Board status.
* This test ensures that players can participate in the gameplay loop (alternating player turns, point updates, question status etc)

Event Log Test
* Formatting of rows
* Matching columns with headers
* CSV escaping.
* Ensuring event ordering is preserved
* This test exists as the game events is intended to produce a process-mining event log. Logs may encounter issues if proper formatting and escaping is not maintained.



GameTest
* Making sure player turns are rotating correctly and in sequence.
* Game initialization - ensuring the players and categories are loaded and the board displays correct information.
* End of game detection.
* Integration with other game aspects (e.g. event logger, score manager etc)
* Behaves correctly when the following occurs:-
    * Question selected
    * Answer checked
    * Updating of scores
    * Questions labelled as used (and questions cant be selected twice)

JeopardyBoardTest
* Initializes board with correct number of categories/questions/answers and values
* Retrieve correct questions based on category.
* Label questions as available or used.
* Prevent invalid selection of categories, category values and answers.
* Ensure the board displays remaining questions by point value
* Ensure the board reports game-over state.

LoggerToolTest
* Verifies log messages are written to the appropriate files and console. 
* Error handling (possible failure of file access)
* Logging errors and possible warnings.

ReportGeneratorTest
* Testing generation of end-of-game reports and their possible formats (txt, pdf, json)
* Ensuring output file is in the correct format.
* Ensuring scores are correctly tallied at end of game.
* Checking stats of players (number of answers correct, wrong, points earned etc)

ScoreManagerTest
* Score increases/decreases accurately (as points are gained/lost for correct/incorrect answers)
* Score does not reset during gameplay.
* Inclusion of new players and resetting of score at beginning of the game.
* Ensure the score matches the format of the game.

System Test
* A system test was also carried out in which the following activities occurred:-
* CSV loaded
* 2 players included in game.
* All questions answered(mixture of right/wrong answers and right/wrong data formats.)
* Game-over state
* Final report generated.
* Game_event_log.csv created

Results of System Test:-
* CSV successfully loaded
* Players registered in game
* Used questions tracked accurately
* Status Board provide update of available questions
* Board updates accurately.
* Incorrect data values not accepted for categories, point values and question answers.
* No crashes.
* Report and game event log successfully created with accurate data.
<img width="975" height="524" alt="image" src="https://github.com/user-attachments/assets/fac02d00-b481-43f7-b6a6-cdc338c22d4d" />

<img width="884" height="351" alt="image" src="https://github.com/user-attachments/assets/eace3d72-be29-4a92-8c97-2c729585c491" />


Overall test results indicated that the Jeopardy Multi-player game performed in the manner it was intended to and met intended requirements set. 


🔗 Navigation

[Home](Home)
