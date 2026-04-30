Welcome to the ShipBattle wiki!

**USE CASE DIAGRAM:**

<img width="612" height="442" alt="wiki" src="https://github.com/user-attachments/assets/f46a3f0e-be55-4434-90d2-8e13d7a00a6a" />

### Actors
- **Player**: the human user who sets up ships and plays the game.
- **AI Player**: the computer opponent that takes its own turns during gameplay.
- **Game Admin**: represents the game control side of the system that helps manage or start the game flow.

### Use Cases
- **Play Game**: the main overall goal of the system. This represents the full gameplay experience from setup to turn-based play.
- **Set Up Ships**: the player places ships on the board before the match begins.
- **Assign Power-Ups to Ships**: during setup, power-ups are attached to ships to add strategy and special abilities.
- **Take Turn**: this represents the main turn-based loop of the game once setup is complete.
- **Player Takes Turn**: the player performs an action during their turn, such as attacking or using an ability.
- **AI Takes Turn**: the computer opponent performs its move during its turn.

Overall, the diagram shows the core structure of Ship Battle: the game starts, ships are set up, power-ups are assigned, and then the player and AI alternate turns until the match ends.

### Challenges

Some of the stuff we used to build this program is not in the standard Java library, so we had to learn how to download new libraries. It is also some of our first times using GitHub ever, or managing our own GitHub project, so we had to take some time to learn how stuff worked and take extra care of not causing conflicts or overwriting each other's code. We have also never worked with JavaFX before so it's been a learning curve.

### Update to Use Case diagram
Although we had some challanges trying to figure out how to implement certain sections of our planned story boards such as "how to implement a drag and drop for the ships" instead of having it as a click to place like we did in our initial code. we were eventually able to implement exactly as we planned the system design with the contribution of our members. We also did not have to make any changes to our use case diagram since we are on-track for the project as it was planned for now.

### Implementation summary

Board.java: This provides the Board class, used for the player's board and the bot's board, and methods to add and remove ships and display information.  

Cell.java:  Holds information about Cells by including a Cell enum to represent cell states, as well as including GUI helper methods to give information to correctly render cells based on their state.

Main.java:  Allows the user to start the game, then either pick areas to pick their ship, or randomizing the board

RandomShip.java: This provides the makeShip() function used to generate a full board of randomly placed ships, and some helper methods.  

ShipBattleGUI.java: This is the GUI for the game, which also includes the logic for pressing its buttons and dragging ships onto the board.


***
Final sprint
***

### Change log
Our architecture remained consistent, only adding new buttons for powerups, ship abilities, and playing again. Speaking of playing again, it was not originally highlighted in our requirements, but a week before the due date, we decided to add it to the requirements to make the experience for the player better. This allows for easier replayability, as the user will no longer have to close the window and reopen it to play again. We also decided to remove a powerup, communication disruption, which was supposed to prevent your opponent's abilities from being used next turn. However, because we did not have time to implement ability use and powerup use for the bot, this powerup would've been useless, therefore, it has been scrapped.


### Technology used
For our language, we have used Java for all code in this project. There were plenty of libraries that we have implemented through Java, including JavaFX to handle GUI, the util library to get access to ArrayLists and Scanners, and the enum class to store cell states in a compact way. In terms of designing the architecture, we found draw.io to be an amazing tool for making the storyboards for each issue. 


### Contributions and Design Decisions

Work was initially distributed based on who made the storyboard for each sub-issue, and for things that were already completed we discussed what work can be re-distributed to make sure everyone gets as close to an equal amount of work as we can.

Liam North: Made framework for powerups, implemented the Blackout, Rebuild, and Reposition powerups

Connor Harrison: Made algorithm for ship randomization and the framework of implementing it in GUI, made non-GUI version of turn flow (not used in final product), implemented Carrier Ship Ability and Shield Powerup

Sristhuthi Chakravarthy: Created and implemented on the initial GUI for Sprint 1. Implemented the Frigate ship ability and its related GUI components. Also worked on the Radar power-up, created the win/loss screen to display whether the player or bot won, and added a “Play Again” button that resets the game.  Continuously worked on the GUI and fixed anything that broke the UI along the way.

Yasah Sai Chandra: Implemented the bot for the game and also implemented the drag and drop configuration. Implemented the submarine nuclear ability.

Ray DeSoto: Made the original Cell and Board framework, which the game was built on. Worked on the power-up and ship ability ideas, implemented the Battleship and reinforcements features, which allow the battleship to continue shooting if the player hits an enemy ship. And reinforcements, which reset the abilities of the ships as long as they are still alive. 

### Software Reuse

We did not directly reuse code from other authors.



