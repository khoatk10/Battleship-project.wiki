## 1. Error in placing boats on the grid: The selected boat doesn't appear at the chosen spots as the player's mouse pointing at on the grid, it jumps randomly on the grid.

- Found the bug in DoDeployClick() and fixed it by changing row value
![image](https://user-images.githubusercontent.com/42259065/46780281-8b77a600-cd67-11e8-9f39-ae6f56c7e43e.png?raw=true)
- Found the bug in DrawDeployment() and fixed it by uncommenting DrawRactangle and Drawtext and change the parameters
![image](https://user-images.githubusercontent.com/42259065/46780376-1eb0db80-cd68-11e8-89fe-28fb5cdc1bab.png?raw=true)


### 2. HandleDeploymentInput() handles user input for the Deployment phase of the game like selecting the ships and deploying ships
- There is a bug to input the Keycode value. For example, we want to press Esc if we want to go back to Main menu. So, we have changed the Keycode like vk_ESCAPE into EscapeKey or Vk_Up into Upkey
![image](https://user-images.githubusercontent.com/42259065/46780135-d6dd8480-cd66-11e8-9933-4176b8a61227.png?raw=true)

### 3. Game resources errors that have some bugs from the code conversion. For example, we found DrawTextlines and Drawbitmap contain the missing parameters or incorrect name
Found bugs
DrawTextLines
![drawtextlines](https://user-images.githubusercontent.com/42259065/46581768-cdfc6280-ca89-11e8-8e46-d316e2c68ee1.PNG?raw=true)
DrawBitmap
![loadbitmap](https://user-images.githubusercontent.com/42259065/46581788-fe440100-ca89-11e8-8868-65e769aa6dc9.PNG?raw=true)

Fix bugs
![drawtextlinesfixed](https://user-images.githubusercontent.com/42259065/46581796-1ca9fc80-ca8a-11e8-96a6-e85274d32687.PNG?raw=true)

![loadbitmapf](https://user-images.githubusercontent.com/42259065/46581799-27649180-ca8a-11e8-9af9-fae09252f2ff.PNG?raw=true)

### 4. EndingGameController contains one error about DrawTextLines and we have fixed it 
![drawtextlinesfixed](https://user-images.githubusercontent.com/42259065/46581905-8b3b8a00-ca8b-11e8-9b54-1db494a8e637.PNG?raw=true)

![drawtextlines](https://user-images.githubusercontent.com/42259065/46581906-8b3b8a00-ca8b-11e8-9ef9-614ac1166b08.PNG?raw=true)

### 5. MenuController has one error about DrawTextLines and we have fixed the same way by changing the parameters

![drawtextlines](https://user-images.githubusercontent.com/42259065/46581947-f6855c00-ca8b-11e8-94ee-0fb4b05b2fe3.PNG?raw=true)

fixed bugs

![drawtextlines1](https://user-images.githubusercontent.com/42259065/46581948-f71df280-ca8b-11e8-86c9-f899df4a8d11.PNG?raw=true)

*error initialise a new ractangular at the mouse new loction to navigate the location of the boat to appear at the rigfht area.

![15902745_778562192292472_2130639301_o 2](https://user-images.githubusercontent.com/42259144/46812583-bc37f980-cdc0-11e8-8b3a-3ee67d343f8a.png?raw=true)

*mistakes in putting brackets in mathemathtics rules causes wrong results.

![15902745_778562192292472_2130639301_o 2](https://user-images.githubusercontent.com/42259144/46843201-647bab80-ce1d-11e8-9a70-e56fc45f6f31.png?raw=true)

*error changing assign the inappropriate value for the handle.

![15902745_778562192292472_2130639301_o 2](https://user-images.githubusercontent.com/42259144/46812604-cb1eac00-cdc0-11e8-955c-3385790d73a5.png?raw=true)



### 6. Game controller: is responsible for controlling the game and manage user inputs and display the game state 
- we have found some bugs about StartGame() class to create a new game and how the player or Ai grids change over the game
![image](https://user-images.githubusercontent.com/42259065/46779881-90d3f100-cd65-11e8-9539-ef3b161e7ed5.png?raw=true)
### 7. HandleHighScoreInput() Class it can handle the user input during the top score screen 
-  we found a bug from Keycode for EscapeKey and ReturnKey
![image](https://user-images.githubusercontent.com/42259065/46805060-ecc36780-cdaf-11e8-8677-7ea2ac5cb963.png?raw=true)

### 8. Discovery Controller: we have extended features, such as: changes background to menu controller, reset characters and player.
![image](https://user-images.githubusercontent.com/42259058/46844695-eb338700-ce23-11e8-9fe3-da0c64b068f2.png?raw=true)

![image](https://user-images.githubusercontent.com/42259058/46844852-6dbc4680-ce24-11e8-8d93-7d478b3221b0.png)?raw=true)



