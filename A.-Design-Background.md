This part of the report will go over the game set up as well as the rule used to make the game. 

## Game Set-up
<img width="571" alt="Screen Shot 2023-12-17 at 11 00 01 PM" src="https://github.com/HuanProjects/ECE287_checker/assets/153384890/f9652f3d-4249-4b3d-a142-d7a3f812db2b">

All the pieces should be on the dark square of two colors red and white with 12 pieces of each color. 

## Moves
* Players take turns playing the game. 
* Checkers can only move diagonally on the dark squares.
* At the start of the game, checkers can only move forward, meaning toward the opposite player's side. 
* Checkers may move up and down then they become "kings" by reaching the last row of the opposite side. 
* You can only move once per turn unless you are jumping. In order to jump you need to move a piece diagonally over the opponent piece into an empty square. The jumped over piece will be captured. (Image below)
<img width="571" alt="Screen Shot 2023-12-17 at 11 08 27 PM" src="https://github.com/HuanProjects/ECE287_checker/assets/153384890/67c03b81-d901-41be-a7b3-d71b7c777f33">

(credit for image and rule above: https://www.usatoday.com/story/graphics/2023/01/23/how-to-play-checkers-rules-strategy/10795787002/)

## Note: 
From here, the rule for addition jumping will be implemented as below. The piece that a player took jumping can jump as many times as possible until it run out of possible jumping move. (This rule is revised from the only 2 jump max as my house rule and I grew up playing with this.)