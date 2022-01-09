### 1. Location class:

This class represents a geo location <x,y,z> of the node in 3D space.

``Double X`` – Represents the x value in the 3D space.
 
``Double Y`` - Represents the y value in the 3D space. 
   
``Double Z`` - Represents the z value in the 3D space.

### 2. Node class:

This class is designed to create a node/vertex in the graph. Each node in the graph has the following:

``Int ID`` - Represents a unique ID for the node.

``Double weight`` – Represents the weight of the node (will be use in the next classes).

``Int tag`` – Represents a tag, one of two numbers that describes a state, of the node (will be use in the next classes). 

``Location pos`` – Represents the location of the node in the graph.

### 3. Graph class:
 
This class is design to represent the graph. Each graph has a the following:

``Int counter`` - counts the changes in the graph (added node/added edge/removed node/ removed edge).

``Hashmap<Integer, Node> nodes`` – saves the nodes of the graph in a pair of (key)node id: (value)Node.

``Hashmap<Integer, Hashmap <Integer,double>> out_edges`` – saves the information of all the out edges from every node in a set of (key) source id: (value) a hash map of (key) destination id: (value) weight.

``Hashmap<Integer, Hashmap <Integer,double>> in_edges`` – saves the information of all the in edges to every node in a set of (key) destination id: (value) a hash map of (key) source id: (value) weight.

The graph has the following functions:

* ``addNode(int id, Location position)`` – add a new node to the graph by his ID and his location.
* ``addEdge(int source, int destination, double weight)`` – add a new edge to the graph by his source and destination ID and his weight.
* ``removeNode(int id)`` – remove/delete a node in the graph by his ID. 
* ``removeEdge(int source, int destination)`` – remove/ delete an Edge from the graph by his source and destination ID.

### 4. GraphAlgo class: 

This class has algorithms that can be run on the graph. The GraphAlgo has an graph parameter ``Graph graph`` in order to activate the functions on that graph.

The GraphAlgo has the following functions:

Because all of the graphs we get from the server are a connected – we can get from evert node to all the nodes in the graph, we don’t need to check if the graph is connected, and we use the following functions:

* ``shortestPath(int start, int end):`` This algorithm gets two id numbers (source node's id and destination node's id) and return a list  of the nodes we visited in the shortest path between two vertices. In order to check the shortest path, we will use a variant of Dijkstra that return an hashmap that represents the previous node id of every node (from who we got to this node). For example: if we went from node A to node B, in the dictionary at the node B id we will add node A because A is his previous.

  for more information about Dijkstra Algorithm: [Dijkstra](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) or watch this video [video](https://www.youtube.com/watch?v=XB4MIexjvY0)

* ``center():`` This algorithm return a node ID that represent the center of the graph. A center is determined by the minimum length of the group that contains the longest path of every node. In order to find the center we will use a variant of Dijkstra that return an hashmap that represents the previous node id of every node (from who we got to this node). (just like in shortestPath).

* ``Tsp(list <Integer> cities):`` this algorithm get a list of cities/node's id and return a list of the nodes that are in the shortest path that visits all the cities/nodes that given to us. 
    
    for more information about the TSP problem: [TSP problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem).

* ``save(String file)/load(String file):`` saves the graph to Json object and loading the graph from Json String.  

### 5. Agent class: 
This class define an agent for the game. Every agent has the following:

``Int id ``-  Represents a unique ID for the agent.

``Double Value`` - saves the points this agent gained by capturing a Pokémon.

``Int src`` – Represents the agent current node id position.

``Int dest`` – Represents the ID of the node he need to go to.

``Double speed`` – Represents the agent speed in the game.

``Location pos`` – Represents the agent 3D location on the graph.

``Boolean tag`` – tell us if the agent has been assigned to capture a Pokémon or not. 

### 6. Pokemon class: 
This class define a Pokémon in the game. Every Pokémon has the following parameters: 

``Double value`` – Represents the amount of point the agent gets if he captured the Pokémon.

``Int type`` – tell us the type of the edge this Pokémon is on: -1 if the source ID is bigger than destination ID and  1 if the destination ID is bigger than the source ID.

``Location pos`` – Represents the Pokémon 3D location on the graph.

### 7. Client class:
The client class is responsible for the connection between the player and the server and give to the user all the information about the stage of the game (type of graph, the information about the agents and Pokémon's, the time of the stage etc..). 

This class has provided to us by our professor.
 
### 8. Student_code class: 
In the student_code class we take all the information from the client and we need to use it in order to run the game and decide which agent is going to where. 

In the main function we will save all the information from the client in several objects. Then, we will allocate all the agents in the first Pokémon's position just for a better start and if the number of agents is bigger then the number of the Pokémon's, we allocate the rest in the center of the graph by using the center() function of GraphAlgo. 

After we allocated the agents at the beginning of the game we will activate the game. While the game is running we keep pulling all the information from the client and we will assign to every agent a Pokémon that on the graph.
For every agent we are going through the list of the Pokémon's ans we are searching for the closest Pokémon in the graph/ currently in the game. For each Pokémon we will check if he's been captured by another agent or not.
We are going through all the Pokémon that are currently on the graph/ in the game and check if they been captured/tagged or not. If not, were going through all the agents in the game and check if one of them is available  - has no path to go through. 

Then, if the Pokémon hasn't been captured  we will calculate the total time it will take the agent to reach to this Pokémon. The Pokémon with the lowest total time will be chosen, gets the path to that Pokémon and the Pokémon will be captured. 
We continue to do this until the time of the game has ended or until the player will press the stop button which turn off the game.    

![uml](https://github.com/Almog-David/OOP_Ex4/blob/main/src/Pictures/Ex4_UML.png)

