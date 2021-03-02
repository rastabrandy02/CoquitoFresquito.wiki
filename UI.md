# UI
## Menu workflow and analisys
- The first menu we see is the tittle screen in wich the player can only start the game. After the tittle and the introduction the player enters the game menu.  
<p align="center">
<img src="https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/UI/title_screen.png" style="width:200px;height=150px;">
</p>  
On the top left of this menu we can see the player current score and in the top center, the total highscore. Under the highscore we recognice some capital R's and each one of them represent one use of the dodge.
If we descend to the bottom left corner we can recognice the player's energy bar with three diferent colors to make it more readable and, under that bar, the current active power-up and the time remaining.
If the player dies, the energy bar will be substituted with a "Continue?" message and the seconds left to introduce more coins (from 10s to 0s). If this timer reaches 0, the bottom left UI will be substituted with a small message that asks the player for three letters in order to identify him and store the player's score in the leaderboard of the arcade machine .  
 
On the right side of the game menu we see the same UI, that only appears if there is a second player (Except for the score, that will remain at 0).  
- The leaderboard is the menu that appears after dying and shows the highscores stored in that machine.  
- If a stage is divided in two parts (high altitude and low altitude), the player must defeat at least 70% of the enemies of the high altitude part, if not, a black screen will appear with the % of enemies defeated and a message indicating that the approximation has failed and the mission is aborted, returning the player to the start of the stage.  
- If the player is not able to defeat the boss of the stage in the time given, a similar menu will appear and the player will return to the start of the stage or to the start of the low altitude section, depending on the stage.  
- After completing each stage, the player will see a screen with the % of enemies destroyed and a small animation that depends on the boss of the stage. - After this menu, the player will see a screen with the nuber of the stage that has been cleared, the special bonus score, the new maximum energy, the energy that has been refilled and the final addition of score for each dodge (R) that has not been used.  
- The last menu appears after defeating the final boss, wich is only the conclusion of the story  