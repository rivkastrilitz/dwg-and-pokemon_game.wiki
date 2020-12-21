# Weighted Directed Graph:

# The Pokemons game:

This project conation two main projects one is the Weighted Directed Graph, and the second one is The Pokemons game.
in the pokemons game project, I used different classes include classes from the Weighted Directed Graph project.
in these wiki pages, I will specify each of the projects, explain the functions I used,
 give examples that this project can be used for, and more.

# Weighted Directed Graph:

the Weighted Directed Graph include in it a couple of classes
I will explain each class and its usability.

 ## NodeData:
this class represent a vertex in a graph, the NodeData implements from the node_data interface

### objects of the NodeData class:
* **key** - the node contains a unique key that represents his id
* **Node_Location** - a location the represent as an object of Geo_Location, an inner class in the NodeData,
 that holds the location of the node by a point with values of x,y,z.
* **Node_Info **- the node contains info that can be used to insert information about the specific node
* **Node_Tag** - a tag used by the algorithms at the DWGraph_Algo class
* **Key_Counter** - key counter that selects an id for the node if the id was nor inserts by the user to the constructor of the node
* **Node_Weight** - the node weight - can be used for functions

### functions in the NodeData class:
* **set and get** functions for the location of the node
* **set and get** function for the information that the node contains
* **set and get** function for the tag of the node
* **set and get** function for the weight of the node

the NodeDate class contain an inner class Geo_Location

## Geo_Location:
this class implements the geo_location interface
the Geo_Location have information on the values x,y,z
that can represent a coordinate at a 3-dimensional world

*  **distance** - This class has a distance function that calculates the distance between two locations by the values of x,y, and z.

 ## EdgeData:
this class represent an edge between to vertices in a graph, the EdgeData implements from the edge_data interface

### objects of the EdgeData class:
* **Src** - the edge class conation object that contains the id of the source vertex of the edge
* **Dest **- an object that contains the id of the destination vertex of the edge
* **Edge_Info **- info that holds information about the specific edge
* **Edge_Weight** - Weight of the edge that represents the distance between the two vertices 
* **Edge_Tag **-tag of the edge that can be used by the algorithms at the DWGraph_Algo class

### functions in the EdgeData class:
* **set and set** functions to the source vertex of the edge
* **set and get** functions to the destination vertex of the edge
* **set and get** functions to the information about the edge
* **set and get** functions to the tag of the edge
* **set and get** functions to the weight about the edge
  
## DWGraph_DS:
this class represent a Weighted Directed Graph, the DWGraph_DS implements from the directed_weighted_graph interface

### objects in the DWGraph_DS class:
* **Graph_nodes** - a collection of node_data that represents the vertices in the graph.
I chose this collection to be a hashmap so it will be possible to reach any information about a vertex in the graph at O(1),
the key of the hashmap is the vertex id and the value is the vertex itself.
* **MC** - mc which holds the number of changes that have been made in the graph
* **Edge_count** - Edge_count that represent the numb er of edges in the graph, I use a specific object for this purpose,
 so that will be possible to know the number of edges at the graph in O(1)
edges of the graph:
the edges of the graph are represented by two collection one that holds information about edges that go out from a specific node, and the second is a collection for edges going into a specific node
* **Graph_Edges_go_in** - a collection of edges that go into the node in the graph, this collection is a hashmap inside of a hashmap, the main key is the id of the source node and the value is another hashmap that contains all the edges going in this node, the inner hashmap key id the id of the destination node of the specific edge
* **Graph_Edges_go_out** - a collection of edges that go out from a node in the graph, this collection is a hashmap inside of a hashmap, the main key is the id of the source node and the value is another hashmap that contains all the edges going out from this node, the inner hashmap key id the id of the source node of the specific edge

### functions in the DWGraph_DS class:
* **getNode** - get a vertex from the graph by the vertex id, if there is no such a vertex return null
* **getEdge** - get an edge from the graph by the edge source vertex id and the destination vertex id, if there is no such an edge return null
* **addNode** -add a new node to the graph; if this node id already exists do not add the node
* **connect** - connect between two vertices in the graph only if the two of the vertices are in the graph, by the id of the source vertex and the id of the destination vertex. 
if the edge already exists do nothing, if inserted exists edge with a different weight the function just change the edge weight
* **getV** - this function returns a collection of all of the vertices in the graph, this function operates at O(1).
 that because the collection used in the graph to hold the vertices is a hashmap.
* **getE** - this function returns the collection of edges that goes out from the vertex id that the function gets.
the function operates at O(1) because the information about the edges in the graph kept in a hashmap inside of a hashmap.
* **remove node**- this function removes a vertex from the graph if the vertex exists in the graph, the function also delete all of the edges that are going out from the vertex, and all of the edges that go into that vertex
* **remove edge** - this function removes an edge between two vertices in the graph, remove the edge only if the two vertices and the edge exists in the graph.
* **node size** - return the number of vertices in the graph, operates at O(1) because it returns the size of the collection of the vertices.
* **edge size**- return the number of the edges in the graph, operate at O(1) that is because the function uses the object edge counter that counts the number of edges.
* **get MC**- return the number of changes in the graph at O(1), the function uses the MC counter to return the number of changes.
* **equals** - return true or false if the object of type graph that the function gets is equal to the current graph. 
compare the number of vertices, edges, and check if all of the vertices are similar, and if the edges are equal.

 ## DWGraph_Algo:
this class represents an algorithm that operates on a Weighted Directed Graph, the  DWGraph_Algo implements from the  dw_graph_algorithms interface.

### objects in the  DWGraph_Algo class:
* **Graph1** - is a Weighted Directed Graph that the class operates on.

functions in the DWGraph_Algo class:
* **init** - initiate a graph, by the graph the function gets
* **get graph** - return the current graph that the algorithms operate on 
* **copy** - return a deep copy of the graph by copying all the nodes and the edges that go out from each node.
* **is connected** - this function returns true or false if the graph is connected or not, return true only if from any vertex in the graph it can be reached to any other vertex.
doing so by first chose a vertex and from the graph and use an inner function path_to_all,
 that returns true if it can be reached from this vertex to all of the vertices in the graph.
if the inner function returns true that creates a copy of the graph with the same vertices but all of the edges go the opposite way, doing so with the inner function copy_backward.
then check, if the new graph is connected with the same vertex, if so return true. else false.
* **shortest Path Dist** - return the shortest path from a vertex in the graph to a second vertex.
return the distance only if there is a valid path from one vertex to the second and only if the vertex is in the graph, if not return -1. calculate the path by an inner function  short_path_by_edge
* **shortestPath** -this function returns a list that contains the id of the vertices in the path from one vertex to another vertex, by the two id vertices the function gets, if there is no path between the two vertices or that one of the vertices is not in the graph return null. 
doing so by using an inner function that returns a hashmap that contains all of the vertices in the path and their privies vertex in the path, with this information the function create a list ordered by the id of the vertices in the path
* **short_path_by_edge** - this an inner function that uses an inner class called node extend, this class gets a node and uses its id, and holds information about his previous - parent and its distance from a source node.
this function return a hashmap conation all of the nodes extends that their node in the path from the two nodes, the function uses the Dijkstra algorithm to find the shortest [ath between two vertices
* **save** - this function crate a string ordered in a JSON pattern that conation all of the graph information and save the JSON to a file by the name of the string the function gets
* **load** - load a graph and initiate the graph to the graph algorithms, loading the graph from a file named by the string the function gets.
this function uses an inner class called directed_weighted_graph_json_deserializer,
this class can create a graph by two types of JSON, after crating the graph return it,

# The Pokemons game:

the pokemon game is a game that operates by a server created by Boaz. Benmosche, the game contains 24 levels (0-23), each level operates with a graph, number of agents, and a number of pokemones.
the purpose of the agents in the game is to eat as many pokemons as possible and get a higher score with the lowest number of moves they can make.
each level had a different time to be completed, in our program, we create an algorithm that operates the agents that they will collect the higher score possible with the minimum number of moves. to complete the algorithm in the class Ex2, a class that operates the algorithms on the levels, the class uses many classes such as CL_Agent, Arena, CL_Pokemon.
each level is represented on the screen with a graph, the agent's moves, pokemons , and the time lest to the specific level.

## Ex2:

this class operates as a test class to the algorithms to make a higher score with the lowest amount of moves. the Ex2 class implements from the Runnable interface. 

### objects in the Ex2 class:
* **id** - represent the id that the user insert then he can save his score with the id he inserted to the server.
* **scenario** - the number of scenarios that the user will enter to play at, the number of levels 0-23.
* **user** - refer to the thread that will run while using the function run in the class.
* **_screen** - refer to a frame object that is a new window that the panel will operate on.
* **game_arena** - an arena object that helps to calculate data for the algorithms in the Ex2.
* **entry** - refer to the object that operates the window open at the begging of the game to calculate data about the id of the user and the scenario he chose.
* **panel** - the panel refers to the graphic context shown in the frame window.

### functions in the Ex2 class:
* **main** - the main call the run function in two options, the first option is the 
the user inserts the id and the scenario number to the command line and then the thread run, the second option is the user can insert the id and scenario through the entry window.
* **run** - this function operates as the run for the thread in the Ex2 class.
this function first creates a game base on the scenario number the user insert, then login to the game with the id the user inserts.
then initiate the graph to the graph algorithm by the information about the graph from the game. set the arena object to contain the graph and the pokemons.
then add all the agents to the game with the start vertex next to the pokemons with the highest value.
 after the initial part, the function runs the game.
while the game is running the information about the pokemons, agents, and time left is updated to the graphic context of the game.
the function call an inner function to set all the information in the arena, information about the agents and pokemons from the game.
then make the game move, that the function will not call a huge amount of moves, the function uses the sleep function on the thread. the time the function stated sleep depends on if there are any agents in the same edge with a pokemon or that there are 7 seconds left to the game.
* **init_graph_to_algo** - this function get an information string of the graph in the game and a scenario number, then create a file with the scenario number that contains the graph information.
then the graph algorithm loads the file with the graph scenario number.
* **init_pokemones**  - this function gets information about the pokemons, creates a list of pekemons then initiates the pokemons in the arena object by the list. then return a Priority Queue of pokemons ordered by the highest vales in the top by the compare to function.
* **add_all_agents** - this function adds a number of agents according to the number allowed in the information from the game. 
when adding an agent set his starting vertex to be the vertex next to the highest value pokemon available.
after finish adding the agents set each agent pokemon to search.
then initiate the arena collection of agents.
* **random_node** - return a random node id from the current graph
* **game_full_move** - this function is the main function to make the updates according to the string information fron the game.
first, the function set the pokemons in the arena, then set the agents details in the arena, set the agents pokemon to search, and set the path of vertices agents should take to get to the pokemon they looking for.
* **init_screen** - initiate function to the frame in the bigging of the game

## Arena:
the Arena class help to contain information about the game, information about agents, time to the end of the game, pokemons, graph.
 the Arena also contains functions that useful for the algorithms at the Ex2 class. 

### objects in the Arena class:
* **EPS1, EPS** - this object help to manage the distance of eating a pokemon in the game
* **_gg** - represent the graph that the game operates on
* **_pokemons** - refer to a collection of the pokemons in the game
* **time** - refer to the time until the end of the game
* **_info** - refers to information about the game
* **MIN, MAX** - refer to a minimum and maximum points
*  **agents_information** - a collection that holds all of the information about the agents

### functions in the Arena class:
* **set Time** - set the current time to end the game
* **get Time**  - get the current time to end
* **set Pokemons** - set the collection of pokemons bt the collection gets by the function.
* **set Graph** - set the graph that the game operates on, by the graph the function gets.
* **get Pokemons** - return a collection of the current pokemon information
* **get Graph** - return the current graph in the arena
* **get_info** - return a collection of the information about the arena
* **set_info** - set the information about the graph
* **GraphRange** - return the range of the graph in a two-dimensional range
* **w2f** - get the graph range and resize it to the frame 
* **correct_pokemon_edge** - the function get a pokemon and return the edge that this pokemon is located in the graph by the pokemkn location
* **isOnEdge** - there is 3 function with this name,  this function used by the correct_pokemon_edge to determine the pokemon correct edge on the graph.
* **init_Agents_by_game** - this function sets the collection of the agents by the information from the game that the function gets as a string.
the function create the collection and add al the details from the JSON string to each agent
* **get_Agents_update** - update all the agents in the arena, update each agent by the JSON string the function gets, use the inner function update_agent to update each agent.
* **get_Agents_info** - return a collection of the agents
* **pokemon_contain** - the function gets an agent and returns true if the pokemon the agent is looking for is still in the game
* **pokemon_in_search** - the function get a pokemon and return if the pokemon is being searched by any agent
* **json2Pokemons_update** - the function gets a JSON string that contains information about the pokemons in the game, and with the information update the information about the pokemons in the arena.
* **closest_pokemon** - the function gets an agent and returns the closest pokemon 
from the pokemons that no agent is looking for them.
* **on_pokemon_edge** - return true if one of the agents is currently on the same edge as the pokemon is in a search for.
 
##  CL_Agent:
this class refer to an agent and the information about the specific agent
this class is used by the Arena class.

### objects in the Arena class:
* **_curr_edge** - refer to the current edge that the agent is located on
* **_gg** - refer to the graph the agent operate on 
* **_curr_node** - refer to the last vertex the agent went from or is located at
* **_id** - an id of the agent
* **_value** - return the current value of the agent, can be changed after eating a pokemon
* **_curr_fruit** - refer to the pokemon the agent is in a search for
* **_pos** - the position of the agent.
* **_speed** - the speed of the agent
* **point_arg** - this collection holds the information about the id of the vertices in the agent path
* **node_counter** - refer to the pointer to the current vertex in the path of the agent to the pokemon.

### functions in the CL_Agent class:
* **update** - update the agent detail by the JSON string the function gets
* **get Src Node** - return the source vertex the agent went from
* **toJSON** - a function that generates a JSON string from the information of the agent.
* **setMoney** - set the current value of the agent.
* **setCurrNode** - set the current node of the agent.
* **isMoving** - return true or false if the agent is on a move 
* **toString** - return a JSON string of the agent
* **getID** - return the id of the agent 
* **getLocation** - return the current location of the agent
* **getValue** - return the current value of the agent
* **get Next Node** - return the destination vertex for the agent
* **get Speed** - return the speed of the agent
* **set Spee** - set the speed of the agent 
* **get_curr_fruit** - return the current pokemon that the agent is looking for 
* **set_curr_fruit** - set the pokemon that the agent will look for 
* **get_curr_edge** - return the current edge of the agent by the nodes
* **set Point_arg** - set the collection of the agents by a list of nodes that go in the new path o the pokemon, use the list the function gets, and update the path.
* **getPoint_arg** - return the collection of nodes in the path.
* **add_node_count** - add 1 to the node counter that point to the current node in the path
* **getNode_counter** - return the node counter 
* **setNode_counter** - set the node counter that point to the node in the path

##  CL_Pokemon:
the  CL_Pokemon class refers to the pokemons in the game, the class contains information about the pokemon.

### objects in the CL_Pokemon class:
* **_edge** - refer to the edge the pokemon is located on
* **_value** - the value of the pokemon 
* **_type** - the type of the pokemon ,  if the id of the source node of the edge is bigger than the id of the destination node the type is 1 if the opposite the type is -1.
* **_pos** - the position of the pokemon by a 3-dimensional point.

### functions in the CL_Pokemon class:
* **toString** - return a string of the information about the pokemon
* **get_edge** - return the edge of the pokemon
* **getLocation** - return the location of the pokemon by a 3-dimensional point
* **getType** - return the type of the pokemon
* **getValue** - return the value of the pokemon
* **compareTo** - a corporation function that compares pokemons by their value
* **equals** - return true only if the pokemons are equal, by their value, location, and type.

## Panel:
this class represents a simple GUI class, should represent the graphic context of the game. this class extends JPanel

 ### objects in the CL_Pokemon class:
* **ar** - the Arena object that contains information about the game
* **_w2f** - refer to a Range2Range object, that represents the location of the graph.

 ### functions in the panel class:
* **update** - update the arena object of the panel
* **update Frame** - update the frame, and making adjustment between world range and frame range
* **paint** - paint the pokemones , graph, agents, and all the detail in the graphics context.
* **drawInfo** - a function that used in the paint function
* **drawGraph** - draw the graph with his nodes and edges.
* **draw Pokemons** - draws different types of pokemons according to their position on the graph edges
* **drawAgants** - drawing the agents and their value on the graph
* **drawNode** - draw a node in the graph
* **draw Edge** - draw an edge from the graph.
* **draw Clock** - draw a cloak that counts the time to the end of the game
* **draw Title**- draw a tittle in the graphic context of the game
* **draw level** - draw on the screen the level of the game 

## frame: 
the frame is a window that the panel is operating in it 
this class extends JFrame

## entry panel:
the enter panel is a window that shows at the beginning of a game and gets an id and scenario from the user. this class extends JPanel and implements ActionListener.

### objects in the entry panel class:
* **bottom** - the bottom to start the game
* **L_level** - refer to the label of the level bar
* **T_level** - refer to the text of the level.
* **L_id** - refer to the label of the id bar
* **T_id** - refer to the text of the id.
* **title** - refers to the title in the graphic window.

### functions in the entry panel class:
* **actionPerformed** - preform the start of the game and save the id and scenario the user entered when the user presses the bottom.

## Point3D: 

this class represents a 3-dimensional point, the class implements from  geo_location and Serializable. uses by the location of the agents and pokemons

### objects in the Point3D class:
* **serialVersionUID** - refer to the serial version.
* **EPS1, EPS2, EPS** = help in the calculate of the distance between to points.
* **ORIGIN** - refer to a point3d
* **x** - the value of x 
* **y** - value of y
* **z** - value of z

### functions in the Point3D class:
* **x** - return the value of x.
* **y** -  return the value of y.
* **z** - return the value of.
* **toString** - creates a string that contains information about the point
* **distance** - returns the distance from the current point to another one.
* **equals** -  return true only if the two-point are equals bt the values of, x, y,z

## Range:
This class represents a simple 1D range of shape.

### objects in the Range class:
* **_min** - refer to the minimum position possible
* **_max** - refer to the maximum position possible

### functions in the Point3D class:
* **toString** - create a string that contains information of the range 
* **isEmpty** - return if the minimum is bigger than the max
* **get_max** - return the max
* **get_length** - return the length of the range
* **set_max** - set the max
* **get_min** - get the minimum.
* **set_min** - set the minimum.
* **get Portion** - return the portion by the min
* **from Portion** - return portion by the length and min
 
## Range2D:
 this class contains two Range objects

### objects in the Range class:
* **_y_range** - the y range 
* **_x_range** - the x range 

### functions in the Range class:
* **get Portion** - return a portion as a 3d point by the location and get portion range
* **from Portion** - return a portion as a 3d point by the location and from portion range

## Range2Range:
 This class represents a simple world 2 frame conversion

### objects in the Range2Range class:
* **world2frame** - get the location to compare to the world
* **get World** - return the world
* **get Frame** - return the frame

## login window to the pokemon game:
![main pic](https://github.com/rivkastrilitz/Ex2/issues/1#issue-772070146)

## how the pkemon game look like:
![pokemon game](https://github.com/rivkastrilitz/Ex2/issues/2#issue-772074359)

## resuls bt score and moves to the pokemon game:
![game results](https://github.com/rivkastrilitz/Ex2/issues/3#issue-772074961)

