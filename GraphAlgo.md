In this class I will show and elaborate on the most complex methods in this repository.
In this class I will use mainly the Data Bases: Json and PriorityQueue
The Methods in this class are:
* get_graph - simply returns the graph
* load_from_json - this method will be used to load a graph from json file
* save_to_json - this method will save a graph and will convert it to json file
* shortest_path - this method will return the user a list of the shortest path between two chosen nodes
* connected_component(id1) - this method will recieve key of chosen node and will return a list of all the keys of the nodes that strongly connected to the chosen node (the chosen node have route to the nodes, and the nodes have route to the chosen node)
* connected_component - this method will retun list of lists of all strongly connected components in the graph.
* plot_graph - this method drawing chosen graph by using the data base: numpy and the library matlib

Now I elaborate on the more complex methods and I will show examples of all the methods:
First of all I will create a graph and initiate it in GraphAlgo:
![image](https://user-images.githubusercontent.com/74153058/104612096-81535900-568e-11eb-8f16-9f48e777e2bd.png)

Now I will save the graph to json and then I load it and check if the graph been loaded successfully:
![image](https://user-images.githubusercontent.com/74153058/104612339-c4153100-568e-11eb-98fa-128291024a6b.png)

To save ot json I needed to go through all the node in the graph and kind of push them into the json under the "Nodes" Title and for each of them to enter their "id" - meanning their key and their "pos"- meanning their location.
Also I pushed in the edges in list under the Title: "Edges", and for each of them I pushed their source node under: "src", their destenation node under: "dest", and their weight under: "w". 
For this implemetation i created new Dictionary which will be our step to json, and for each Title I made empty lists in the dictonary and then I pushed in the nodes one by one and then the edges.

This is how the saved graph will be shown:
{"Nodes": [{"pos": "1,2,3", "id": 1}, {"pos": "2,3,4", "id": 2}, {"pos": "3,4,5", "id": 3}], "Edges": [{"src": 1, "dest": 2, "w": 5}, {"src": 2, "dest": 3, "w": 6}, {"src": 3, "dest": 1, "w": 8}]}

To check the shortest path between two chosen nodes first I set up all the weights of all the nodes to the highest float value. Then I started with the source node, which i put it in a PriorityQueue and changed it's weight to be zero.
Then i went trough all his neighbors - meanning all the nodes which the source have edge coming out from it and connecting to them, and then changed their weight to be the source node weight(0)+ the weight of the edge that connect between them, after words I've been putting the nodes in the PriorityQueue and removed the source node from the PriorityQueue and then put it in a list.
Afterwords I started a loop from the destanation and all the nodes that have edge that coming out of them inside the destenation, and now we know that the weight of the destenation is the lowest it can be, so all we have to do is to check if the weight of the destenation is equal to the weight of the edge connected to it plus the weight of the node that the edge coming from, and if it is, then continue this route in the same manner until we get to the source, and  each node that fullfil the condition we put in the end of the list. and after I finish to go through the loop and fill the list I actully finish and I can return the list.

Now example of how to check shortest path between two vertexes in the graph:
![image](https://user-images.githubusercontent.com/74153058/104612770-39810180-568f-11eb-989e-885f97c6f484.png)

To check the connected_component(id) I first made 5 lists and then put in 4 of them the chosen node's id.
Then I changed the tag of all the nodes to -1 except the chosen node which it's tag is 0.
Afterwords I went through all the nodes that the chosen node connected to and put them in a list one by one and change their tag to 0 and then remove them from the 1th list and put them inside other list (3th list) after checking to which nodes they connected.
This list will include all the nodes that the chosen node can get to them.
Now in the same manner from the 2th list I checked which nodes can get to the chosen node (first I changed their tag back to -1) and the remove them from the 2th list and put them in the 4th list which will include all the nodes that have a route to the chosen nose.
My final act in this methods is loop inside of loop which the first will be the nodes inside 3th list and the inside loop is on the nodes in 4th list and in those loops i checked which nodes are exist in both of the lists and then put them in the 5th list by order which this list I retrun to the user.

For the connected_component methos i used the connected_component(id) method.
Firstly I chose a random node form the graph and implemented the method connected_component(id) on it- which from it i recived a list that i put in anotherl list. Then i coninued by excluding the nodes that already in list and continued in that manner untill all the nodes in lists. and of course the all the lists are in another list, which the list of the lists is what I return to the user.  

Here how to use connected_component(id) and connected component methods:
![image](https://user-images.githubusercontent.com/74153058/104612975-6b926380-568f-11eb-8129-5461a9266f42.png)

For plot_graph I used numpy and the library: matlib.
I checked the highest and lowest x and y position according to all the nodes position, and made random position limited in the highest and lowest x and y positions for nodes without positions.
Then I've made 2 lists, one for the x values and the other for the y values and the put the values of the position of every node inside them accordingly.
Then i made the vertexes with the function scatter, finished to plot the graph, and then show it.

Now I will show how easy it to use plot_graph:
![image](https://user-images.githubusercontent.com/74153058/104613131-95e42100-568f-11eb-95ff-fee5edf6ec02.png)

Here how the graph looks:
![image](https://user-images.githubusercontent.com/74153058/104619592-bb285d80-5696-11eb-880a-e8b1c1a777d5.png)

And here are all the outputs of the methods above:
![image](https://user-images.githubusercontent.com/74153058/104619707-dabf8600-5696-11eb-8613-84dae9c3ba2f.png)
