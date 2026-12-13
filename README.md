# Hive for Android (Java)

An Android version of the strategy board game **Hive**, written in Java on a turn-based game framework. Two players place and move insect tiles on a hexagonal board, and the goal is to surround the opponent's queen bee. You can play against another person or against one of two computer opponents.

Built for CS 301, University of Portland, as a four-person team project.

## Features
- **Full piece set:** queen bee, ant, beetle, grasshopper and spider, for both black and white
- **Rules enforcement (`State/HGameState.java`):** legal placement and movement checks, including:
  - the first piece is placed in the center
  - each queen must be placed within the player's first few turns
  - new pieces may only be placed next to your own color
  - moves can't split the hive
- **Win detection:** the game ends when a queen is fully surrounded
- **Touch UI (`HHumanPlayer.java`, `State/HSurfaceView.java`):** a hex board drawn on a custom view; tap to select, place and move pieces
- **Two computer opponents:**
  - `HComputerPlayerDumb`: random legal placements and moves
  - `HComputerPlayerSmart`: places its queen early, then tries to surround the opponent's queen by moving pieces into empty spaces around it, and falls back to random legal moves when no blocking move exists

## Tests
`app/src/test/java/game/hive/HiveTest.java` contains JUnit tests for the game state:
- first piece forced to the center
- copy constructor makes a deep copy of the board
- valid moves move the piece and switch turns
- queen bee placement restrictions
- color placement restrictions
- moves that would break the hive are rejected

## Project layout
```
app/src/main/java/game/hive/
  HMainActivity.java            app entry point and player setup
  HLocalGame.java               turn handling and win check
  HHumanPlayer.java             human player and touch input
  HComputerPlayerDumb.java      random computer player
  HComputerPlayerSmart.java     strategic computer player
  HMoveAction.java, HPlaceAction.java   player actions
  State/                        game state, board, hex tiles, board view
  GameFramework/                course-provided turn-based game framework
app/src/test/java/game/hive/HiveTest.java   unit tests
```

## How to run
Open the project in **Android Studio**, let Gradle sync, then run the `app` configuration on an emulator or Android device (Android 7.0 / API 24 or newer).

## Team
Daniel, Sinai, getCrazy, Ethan Brown

**My role:** I wrote most of the app, including:
- **Game rules and state (`State/HGameState.java`):** placement and movement validation for every piece, the queen-placement and color-placement rules, the check that stops moves from splitting the hive, and win detection
- **Touch UI and board drawing (`HHumanPlayer.java`, `State/HSurfaceView.java`):** the hexagonal board view and tap-to-select, place and move input
- **Game setup and turn handling:** `HMainActivity`, `HLocalGame`, and the place and move actions
- **Unit tests (`HiveTest.java`)**
