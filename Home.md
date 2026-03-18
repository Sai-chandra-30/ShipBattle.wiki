Welcome to the ShipBattle wiki!

**USE CASE DIAGRAM:**

![Use case Diagram](<img width="585" height="400" alt="useCaseDiag" src="https://github.com/user-attachments/assets/cefdd42d-262f-418c-8ef0-f2463f5a535e" />)

The use case diagram shows the main interaction flow of our game, **Ship Battle**. The primary actor in the system is the **Player**, whose main goal is to **play the game**. In order to do that, the player first completes the **Set Up Ships** use case, where ships are placed on the board before gameplay begins. This setup phase also includes **assigning power-ups to ships**, which adds strategy and prepares the player for the match.

After setup is complete, the player moves into the **Take Turn** use case, which represents the main gameplay loop. This part includes both **Player takes turn** and **AI takes turn**, showing that the game alternates between the human player and the computer opponent. These included use cases help show that each round of gameplay depends on actions from both sides.

Overall, the diagram represents the core structure of Ship Battle: the player starts the game, sets up ships and abilities, and then continues through repeated turn-based actions against the AI until the game is over.