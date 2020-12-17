# Welcome to the Pokémon Challenge wiki!  
<img src="https://user-images.githubusercontent.com/57404551/102349508-1b4eb580-3fac-11eb-958e-af340a5a3c2e.png" height="200" width="500">

  
  
<p>&nbsp;</p>
<p>&nbsp;</p>

Here I will explain the different algorithms used to create this game, and in the end I will show the highest scores I got on each level. 
   
<p>&nbsp;</p>

   
   
## GUI:
To create the GUI section of the game, I implemented the MyFrame class that extends the JFrame class.
Depending the on level chosen the and graph that goes with the level, the MyFrame class adds and draws each node, edge, agent, and Pokémon to the frame as well as other information.
 
<p>&nbsp;</p>  
  
  
## Algorithms:
Given that all the graphs are directed and weighted, I needed to implement a function that solves the [Shortest Path Problem](https://en.wikipedia.org/wiki/Shortest_path_problem) and to check its [connectivity](https://en.wikipedia.org/wiki/Connectivity_(graph_theory)). 
To build those functions, I used some well known algorithms:
- DFS and Kosaraju's algorithm to solve the Connectivity problem.
- Dijkstra's algorithm to solve the shortest path problem.  
  
I did it using different data structures to store my data (such as HashMaps, Queues and LinkedLists).
  
  
  
<p>&nbsp;</p>
  
## Game Execution:
Each node, agent and Pokémon has a 3D geolocation to it, using that we can find the edge that each pokemon is located on, meaning we know the source and destination nodes of that edge, and therefore we know that we need to send an agent to the destination node of that edge in the shortest path possible in order to catch the Pokémon.
Now that we know how each agent reaches each Pokémon, we execute the moveAgents function and send each agent in the graph to its nearest Pokémon in the shortest path. To find the closest Pokémon, the game uses the nextNode function which searches the distances from a certain agent to all the Pokémon in the graph, and finds the closest Pokémon and returns the node that the agent needs to traverse to.
  
<p>&nbsp;</p>
  
-----------------------------------------------------------------------------------------------------------------------------  
  
  
<p>&nbsp;</p>
  
  
Highest Scores On Each Level:
  
Level:     | High Score:     
-----------|------------
0| 147
1| 564
2| 275
3| 853
4| 250
5| 79
6| 605
7| 387
8| 88
9| 511
10| 210
11| 2251
12| 79
13| 286
14| 134 
15| 394
16| 246
17| 869
18| 40
19| 315
20| 204
21| 238
22| 254
23| 1007
  
* *All these high scores were reached while maintaining an efficient number of moves (under 10 per second).*  
Scores could be easily be higher if the number of moves was much higher using a smaller sleep time for the threads, but that would be inefficient.

<p>&nbsp;</p>
  
Thanks for reading!   
    
Have a great day