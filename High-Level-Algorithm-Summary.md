The Enigma Dungeon Generator works in 4 steps.

1: Randomize a small 2D array to plan the placement of rooms, hallway nodes, and blank wall regions in the dungeon floor.

![Step 1](https://i.imgur.com/4G5lXYu.png)  
  

2: Using that small 2D array as a blueprint, generate rooms and hallway nodes (white) in their respective rectangular regions of the dungeon floor. The red lines here indicate boundaries between regions. Rooms are not allowed to generate into boundaries. The boundaries are 3 tiles thick so that enough space is left for clean hallways between rooms.

![Step 2](https://i.imgur.com/l6letwF.png)  
  

3: Randomly place doorways off the edges of rooms. Hallway nodes also act as doorways.

![Step 3](https://i.imgur.com/BRer7tZ.png)  
  

4: Create hallways to connect doorways of neighboring regions.

![Step 4](https://i.imgur.com/ahoKqKY.png)


By randomizing the initial planning array and the exact size and location of rooms within their regions, many layouts can be generated.
![](https://i.imgur.com/qybr386.gif)