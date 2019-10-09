# Welcome to the Battleship game Design Documents!
# ✡FAE✡
![](https://user-images.githubusercontent.com/55531324/65669894-e983c300-e076-11e9-863b-78c145f827d4.png)

## # 1. This is my team:
![IMG20190926171013](https://user-images.githubusercontent.com/55516008/65675550-f1e0fb80-e080-11e9-8497-7a57bff90669.jpg)
From Left to Right:
Thian Ful Too, Jiawei Tang Yi Song,Lee Zong Yang

## 2. What is the battle ship game? what is targeted platform, visual style and audio style we plan to adopt?
Battleship game is a war-themed game that could date back to World War 1. It is widespread over the world and has a famous reputation for being a strategy game with some luck element in it. 

The game has two phase. At the first phase, player need to carefully place their ship on the board which will be invisible to the opponent. After the finish of first phase, start the phase for guessing opponent’s ship placement. The game end with one player successfully guess all the opponent’s ship placement and sink it which announce the player as the winner. 

Targeted platforms are desktop PC and laptop running on Windows OS. The game will have a minimalist approach toward the visual style, ambient audio style during planning phase, and instrumental audio style during guessing phase.

## 3. Graphical User Interfaces (possible screens)
### 1. Player Board
![](https://user-images.githubusercontent.com/55531324/65671155-4f714a00-e079-11e9-9b50-f46123e9883e.PNG)

### 2. Game Status
![](https://user-images.githubusercontent.com/55531324/65671165-5435fe00-e079-11e9-82f8-b4e47354b7ac.PNG)

### 3. Firing Status
![](https://user-images.githubusercontent.com/55531324/65671172-56985800-e079-11e9-8e2a-c22de340c95b.PNG)

### 4. Turn Count
![](https://user-images.githubusercontent.com/55531324/65671188-5d26cf80-e079-11e9-8b8a-f2ea4ed5665e.PNG)

### 5. User Connection
![](https://user-images.githubusercontent.com/55531324/65671605-1d141c80-e07a-11e9-9ff4-5bc26339e45b.PNG)

### 6. Quit Button
![](https://user-images.githubusercontent.com/55531324/65671613-1edde000-e07a-11e9-8a17-43d09e0f6be7.PNG)

## 4. Description of each GUI listed in (3)
### 1. Player Board
This is where the program interacts with the user.Where they select where to fire missles.

### 2. Game Status
This is where the state of the game is shown such as scores and how many enemy ships has been taken down

### 3. Firing Status
Firing Status of the player eg how many shots have hit and how many has missed

### 4. Turn Count
A counter that shows what turn the player is on

### 5. User Connection
A text that shows the connection of the player to the network its either connected or disconnected

### 6. Quit Button
The quit button the player can press to quit the game.

## 5. How to play a digital battleship game? (rules or mechanics)
### Mechanics
The game is played on four grids, two for each player. The grids are typically square, usually 10×10, and the individual squares in the grid are identified by letter and number. On one grid, the player arranges ships and records the shots by the opponent. On the other grid, the player records their own shots.
Before play begins, each player secretly arranges their ships on their primary grid. Each ship occupies a number of consecutive squares on the grid, arranged either horizontally or vertically. The number of squares for each ship is determined by the type of the ship. Only one ship can occupy any given square in the grid and the ship cannot overlap with other ships. The types and numbers of ships allowed are the same for each player. These may vary depending on the rules.

### Rules
1.	Arrange your ships on “YOUR SHIPS” grid according to “FLEET” table.
2.	Take turns firing a salvo at your enemy, calling out squares as “A3, B3”, etc. Salvo = number of your ships you have left (use counter)/1 shot (easy).
3.	Mark salvos fired on “ENEMY SHIPS” grid (〼marks water, ☒ marks hit). You must call out when your ship is sunk completely.
4.	Sink ‘em all.

## 6. Resources we need to prepare for battleship game (images, sounds)
### Images
![](https://openlab.citytech.cuny.edu/sp13-group1/files/2013/04/bs-main_menu.png)

![](https://openlab.citytech.cuny.edu/sp13-group1/files/2013/04/bs-player_profile.png)

![](https://openlab.citytech.cuny.edu/sp13-group1/files/2013/04/bs-fleet_layout.png)

![](https://openlab.citytech.cuny.edu/sp13-group1/files/2013/04/bs-game_board.png)

![](https://openlab.citytech.cuny.edu/sp13-group1/files/2013/04/bs-leaderboard.png)

### Sounds
boom.wav

bang.wav

## 7.Resource Available and Lack
[ResourceReport.docx](https://github.com/JiaweiGit1999/Battleship/files/3696961/ResourceReport.docx)

## 8.Coding Standard
[CodingStandard.docx](https://github.com/JiaweiGit1999/Battleship/files/3707137/CodingStandard.docx)

## 9.Error Found
[ErrorFound.docx](https://github.com/JiaweiGit1999/Battleship/files/3707146/ErrorFound.docx)
