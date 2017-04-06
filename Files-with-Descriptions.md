All the files provided with their description

# Battleship

[README.md](https://github.com/ThindAmrit17/Battleship/blob/master/VB/README.md): A readme file that outlines the requirements of the code and basic instructions on how to run the program.

[Build.sh](https://github.com/ThindAmrit17/Battleship/blob/master/VB/build.sh): A shell file that debugs and compiles all the code together.

[Clean.sh](https://github.com/ThindAmrit17/Battleship/blob/master/VB/clean.sh): Is a shell file that 

[contributors.txt](https://github.com/ThindAmrit17/Battleship/blob/master/VB/contributors.txt): Is a text file that shows who contributed to the source code of the battleship project.

[out.log](https://github.com/ThindAmrit17/Battleship/blob/master/VB/out.log): is a log of all the messages and alerts from compiling the code.

[run.sh](https://github.com/ThindAmrit17/Battleship/blob/master/VB/run.sh): Is a shell file that runs the battleship program.

## Resources

[HighScores.txt](https://github.com/ThindAmrit17/Battleship/blob/master/C%23/Resources/highscores.txt): Is where the high scores are saved to.

[Swingame.ico](https://github.com/ThindAmrit17/Battleship/blob/master/C%23/Resources/SwinGame.ico): Swingame Icon

[Swingame.icns](https://github.com/ThindAmrit17/Battleship/blob/master/C%23/Resources/SwinGame.icns): Swingame file

[Animations](https://github.com/ThindAmrit17/Battleship/tree/master/C%23/Resources/animations): A folder containing the animations for the startup and splash screen.

[Fonts](https://github.com/ThindAmrit17/Battleship/tree/master/C%23/Resources/fonts): A folder containing all the font files. Arial, Cour, ffaccess, maven_pro_regular.

[Images](https://github.com/ThindAmrit17/Battleship/tree/master/C%23/Resources/images): A folder containing all the images that are used in the game.

[Panels](https://github.com/ThindAmrit17/Battleship/tree/master/C%23/Resources/panels): A folder that contains the file that controls how the GUI is set up.

[Sounds](https://github.com/ThindAmrit17/Battleship/tree/master/C%23/Resources/sounds): A folder that contains all the sound files that are used in the battleship game.

## src

[DeploymentController.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/DeploymentController.vb): This file handles the user input during the deployment phase. This includes, ships, deploying ships, changing the direction of the ships, randomising deployment and ending deployment.

[DiscoveryController.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/DiscoveryController.vb): This file deals with the battle phase. Handles the discovery input of the game and draws the game during the attack phase.

[EndingGameController.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/EndingGameController.vb): This file is responsible for handling the interactions at the end of the game. Shows the win/lose status, reading in the highsSwinGame.

[GameController.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/GameController.vb): This file controls the game, manages the user input and displays the current state of the game. Changes AI settings based on user defined value.

[GameLogic.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/GameLogic.vb): This module file handles the graphics window, loads the resources and frees the resources and handles the game loop.

[GameResources.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/GameResources.vb): This module file handles all the resources.

[GameState.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/GameState.vb): This file is responsible for representing the state of the game. E.G. whether it's in the main menu, the game menu, the high scores menu etc.

[HighScoreController.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/HighScoreController.vb): This module file handles the saving, reading, drawing, format of the high score data.

[MenuController.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/MenuController.vb): This module file handles all the menu inputs from the main menu, game menu and the settings menu. 

[UtilityFunctions.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/UtilityFunctions.vb): This module file includes a number of utility methods for drawing and interacting with the mouse. 

### Model

[AIHardPlayer.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/AIHardPlayer.vb): This file is a hard AI setting. This player know the direction of ships once it has hit it twice. If the ship has not been destroyed it will shoot the other way. If the ship still hasn't been destroyed then it will know it has hit multiple ships.

[AIMediumPlayer.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/AIMediumPlayer.vb): This file is a medium AI setting. It will try to destroy a ship if it has hit a ship.

[AIOption.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/AIOption.vb): This file is a Enumeration of all the AI settings. Hard, medium and easy.

[AIPlayer.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/AIPlayer.vb): This file is a type of player. It has the ability to randomly deploy ships and has the functionality to generate coordinates and shoot at tiles.

[AttackResult.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/AttackResult.vb): This class file handles the result of an attack after a shot has been made. 

[BattleShipsGame.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/BattleShipsGame.vb): This class file controls most of the game. It Add both players to the game and checks to make sure both players are added before starting the game. Allows the player to shoot and changes the turn to the other player. Checks if the players have been destroyed. 

[Direction.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/Direction.vb): This file is the enumeration of the ships direction. UpDown, LeftRight.

[ISeaGrid.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/ISeaGrid.vb): This interface file is the read only interface of the grid. It allows the player to see and attack their opponents grid.

[Player.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/Player.vb): This class files handles the interface of the player. It can also check if all the ships have been destroyed. 

[ResultOfAttack.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/ResultOfAttack.vb): This file is the enumeration of all the possible results of an attack. Hit, Miss, Destroyed, ShotAlready, GameOver.

[SeaGrid.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/SeaGrid.vb): This class file is the grid itself. This can also be used with SeaGridAdapter to mask the position of the ships.

[SeaGridAdapter.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/SeaGridAdapter.vb): This clas file allows a ship tile to be changed to a sea tile.

[Ship.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/Ship.vb): This class file is the ship itself. Within this class it has the shipname, size, number of hits and location. It is able to add tiles, remove hits taken and if its destroyed or deployed.

[ShipName.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/ShipName.vb): This file has the enumeration of all the shipnames. none = 1, tug = 2, submarine = 3, destroyer = 4, battleship = 4, Aircraft carrier = 5. 

[Tile.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/Tile.vb): This class file is the location on the grid. It will know if it has a ship on it or if it has been shot.

[TileView.vb](https://github.com/ThindAmrit17/Battleship/blob/master/VB/src/Model/TileView.vb): This file is the enumeration of the TileView. Sea, Miss, Ship, Hit.
