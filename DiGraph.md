This Class implementing Directed Weighted Graph, in such manner which will help me to work with edges and their direction: meanning from which vertex(node) they coming from and to which vertex they connecting.
In this class we will use mainly the data base: Dictionary
This class will include some trivial methods such as: 
* v_size - returns the number of vertexes in the graph
* e_size - returns the number of edges in the graph
* get_node - return specific node(vertex) in the graph according to the given key
* get_all_v - returns a dictionary all the vertexes in the graph
* add_node , add_edge, remove_node, remove_ edge - those methods will add vertex or edge to the graph and will remove vertex or edge from the graph accordingly.

And some less trivial methods such as:
* get_mc - this method count the number of changes that been made on the graph and return it to the user.
* all_in_edges_of_node - this methos returns a dictionary of all the nodes that connected to the chosen node, the edges coming from the nodes in the dictionary meanning the edge direction it's to the chosen node.
* all_out_edges_of_node - this methos return a dictionary of all the nodes that the chosen node connected to them, the edges coming out of the chosen node to the nodes in the dictionary.

Here I will show you example of the methods usage and implemetations:
![image](https://user-images.githubusercontent.com/74153058/104607820-e193cc00-5689-11eb-85fe-928fb5f233e1.png)

And this is the output we will get:
![image](https://user-images.githubusercontent.com/74153058/104607970-0f791080-568a-11eb-8bcf-1cc083e4e32d.png)


