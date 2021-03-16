## Menu workflow and analysis

<p>
<img src="https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/UI/workflowdiagram.png" heigth=700 width=500 >
</p>
- The first menu we see is the tittle screen in which the player can only start the game. After the title and the introduction, the player enters the game menu. 
On the top left of this menu, we can see the player current score and in the top centre, the total high score. Under the high score, we recognize some capital R's and each one of them represents one use of the dodge.
If we descend to the bottom left corner we can recognize the player's energy bar with three different colours to make it more readable and, under that bar, the current active power-up and the time remaining.
If the player dies, the energy bar will be substituted with a "Continue?" message and the seconds left to introduce more coins (from 10s to 0s). If this timer reaches 0, the bottom left UI will be substituted with a small message that asks the player for three letters in order to identify him and store the player's score in the leaderboard of the arcade machine.    
On the right side of the game menu we see the same UI, that only appears if there is a second player (Except for the score, that will remain at 0). 
<p align="center">
   <img src="https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/UI/title_screen.png" width=318 height=359>
</p>   

- The leaderboard is the menu that appears after dying and shows the high scores stored in that machine.  
![](https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/UI/HUD.png)


- If a stage is divided into two parts (high altitude and low altitude), the player must defeat at least 70% of the enemies of the high altitude part, if not, a black screen will appear with the % of enemies defeated and a message indicating that the approximation has failed and the mission is aborted, returning the player to the start of the stage.  

- If the player is not able to defeat the boss of the stage in the time given, a similar menu will appear and the player will return to the start of the stage or to the start of the low altitude section, depending on the stage.  

- After completing each stage, the player will see a screen with the % of enemies destroyed and a small animation that depends on the boss of the stage.

 - After this menu, the player will see a screen with the number of the stage that has been cleared, the special bonus score, the new maximum energy, the energy that has been refilled and the final addition of score for each dodge (R) that has not been used.  
![](https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/UI/missioncompleated.png)


- The last menu appears after defeating the final boss, which is only the conclusion of the story  

## Spritesheets

![Life bar](https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/Art/UI/life%20bar.png)

![Energy & score](https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/Art/UI/score%20numbers%20and%20energy.png)

![Letters & numbers](https://github.com/rastabrandy02/CoquitoFresquito/blob/main/Wiki_Resources/Art/UI/text.png)