## 1 Simulation tool
The implementation of the simulation tool was challenging. I should cover a minimum product viable to create, load, save, update and analyze payment channel based networks. Consequently, I needed an exportable format to work as an internal core to load, save and read the required parameters to display the lightning network. The selected exportable format of my preference was JSON. An object-oriented data exchange language alternative from XML that I was familiar with.

### 1.1 Implementing main object entities

As described on the design specifications and visualized in the UML Class Diagram, the Lightning Network Simulator has an object-oriented architecture. Therefore, designing robust classes for objects creation was required. 

The Channel object contains the following properties:
* **ID**. An Integer object type that stores an identification number. Each ID is unique and is used to find nodes along the network.
* **Fee**. A Double object type that stores the number of the fee imposed by the node who emits the channel.
* **From**. An Integer object type that stores the id from the emitter node.
* **Capacity**. An Integer object type that stores the maximum unit a node can send through this object.
* **To**. An Integer object type that stores the id from the transmitter node.

The transaction object contains the following properties:
* **Payment Request**. A String object type that stores an identification string when a transaction is requested.
* **Created At**. A Date object type that stores the date when a transaction is generated.
* **Expired At**. A Date object type that stores the date when a transaction is expired after being generated.
* **Tokens**. An Integer object type that stores the recipient amount.

The node object contains the following properties:
* **Balance**. An Integer object type that stores the number of units to send transactions. In the lightning network, this unit is measured in satoshis. 1 bitcoin is equal to 1*10000 satoshis.
* **Channels**. An ArrayList object of channels that store channels.
* **ID**. An Integer object type that stores an identification number. Each ID is unique and is used to find nodes along the network.
* **Alias**. A String object type that stores a custom alias for the node. The alias is used in the lightning network to customize the node.
* **Inbound Capacity**. An Integer object type that stores the maximum unit a node can receive through all the channels.
* **Outbound Capacity**. An Integer object type that stores the maximum unit a node can send through all the channels.
* **Transactions**. An ArrayList object of transactions that store transactions sent by the node.

### 1.2 Displaying a lightning network
Generating a lightning network required to first create a network model. A JSON file containing the information of network configuration. Replicating the same scenario as in the lightning network, where all the nodes share public information about their channels, balances, and more settings. However, transactions remains private. Thus, before creating the network model it was necessary to design the JSON architecture to be object-oriented friendly.

There are 2 methods to create a Lightning Network:
1. **Loading a Network**. Create a lightning network by loading an existing network map which meets the criteria of format (JSON) and architecture syntax (object-oriented). This method read the input from the network map and recreates the network simulation by creating the main entity objects.
2.  **Creating a new Network**. Create a lightning network by writing a new network model into a map that meets the automatically meets the criteria of format (JSON) and architecture syntax (object-oriented). This method asks 2 inputs for the generation of the network model. The number of nodes is the input to calculate the network size. The number of channels per node is the input to calculate the number of channels per node in the network. When creating a new network model, the channel capacities and node balances are randomly generated. Making a combined network of different individual outputs. The secret seed from the random generation of values is safely stored in the network map when the model is generated. The secret seed is used to reproduce the same values in further analysis to compare and evaluate the network topology, behaviour and results.

#### 1.2.1 Writing the JSON network map
The network model was composed of JSON objects and arrays. In the lightning network, nodes can send and receive transactions through channels. Therefore, in an object-oriented approach, I defined the three main objects with its characteristics, the node object, the channel object and the transaction object. 

The final model for the network map was based on replicating oriented architecture described in lightning network simulator specification design. The three main object entities are written in the same format the objects are created in the program. This implementation radically improves the creation of the JSON network map with the essential information ready to read and load. The final implementation of the network model is displayed below.

### 1.2.2 Reading the JSON network map
The network map is object-oriented friendly, this allowed me to easily create the required object to recreate the lightning network simulation. 

![Reading method pseudocode](https://raw.githubusercontent.com/whiteyhat/Lightning-Network-Simulation/master/Simulation/src/main/resources/Diagrams/Reading-pseudocode.png)

The accuracy of the reading function was challenging to achieve since it was based on for loops. As an example, the logic behind the function was: 
1. For each transaction of each node in the network map creates an ArrayList of transactions. 
2. For each channel of each node in the network map creates an ArrayList of channels.
3. For each node in the network map creates an ArrayList of nodes, that at the same time each node contains its specific ArrayList of channels and Transaction.

The main complexity of the reading function was in step 3. I had to make sure that the creation of transaction, channels and node objects was procedurally in order.