### **Packman game**

***

This java project represents a general packman game.
***

**The Game goals:**
The goal of the game is for the user to eat as many fruits and packmans as he can within the given game time. 
In addition, the user needs to avoid the ghosts that chasing him, each contact with a ghost cause the user to lose points. Also, the player can't pass throw "wall" (the black boxes on the screen) and each contact with the walls cause the user to lose points.
The game board is actually an image of a Ariel university map. 

**The game options:**



_•Upload game:_
The user can upload a csv game file to the game board.
The file contains the game objects data, each line represent a single object in the game. (G for the gohst, B for the black box and F for the fruits )

For example-

 ![](https://github.com/moriaMaman/OOP_EX2-EX4/blob/master/first.png)














Each location of an object given as a GPS coordinate which represent the actual location of the object in google earth, to display the object on the screen we convert the location to a pixel in the image in the 
correct spot.

	An example of a game display after uploading a file:
![](https://github.com/moriaMaman/OOP_EX2-EX4/blob/master/second.jpg)



_•Manual game:_
After uploading the game, the user will be able to place the player on the screen.
By click on the run button the game will start, now the player will move according to the users clicks on the screen. The movement will be in the direction of the pressed point angel.


_•Automatic game:_
In the Automatic game the player will move without the help of the user, using an algorithm that calculate the path for the player to eat the fruits without passing throw any "walls".

### **The algorithm:**

The algorithm based on the Dijkstra algorithm, which calculate the shortest path from given route options.

The algorithm will calculate all the *possible ways  for a player to reach a single fruit.

*A possible way- a road that doesn’t pass through walls.  Such as the way from 'a' to '1' in the next image.



![](https://github.com/moriaMaman/OOP_EX2-EX4/blob/master/third.png)




For calculate all the possible routes the algorithm will use several function as:

1.	Function that returns all the relevant points of the black boxes- the points that the player can reach (and not in a box).

2.	Function that by given two points check if the player can reach it without passing any box in the way.

3.	Function that by a given point, check all the segment to all the reachable points.-  this segments will represent all the possible routes from the player to a fruit.

After we got all the segments we will play the Dijkstra on it and will get the shortest path to a fruit and will move the player by this path using threads.

![](https://github.com/moriaMaman/OOP_EX2-EX4/blob/master/fourth.png)


***
