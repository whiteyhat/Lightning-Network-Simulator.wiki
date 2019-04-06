## 1. Overall Architecture
The design of the lightning network simulation is based on different modules but all of them following an Object-Oriented design. Each module is responsible to provide an essential features during the simulation and the analysis of it. The main modules to be designed were:
* Analysis module. This included charts and graphs to represent the results of each simulation visually and therefore, reinforce the analysis comparison.
* Simulation module. This included different subsystems to be developed within this module such as the simulation creation, simulation loading and simulation result.
* Toolbar module. This included an elaborated list of settings to be applicable to the simulation, including information about the simulation, the program, start, stop or pause the simulation as well as creating or loading a lightning network.

## 2. Sketches and Mockups
The simulation tool required a GUI to be developed before creating/loading any simulation. Prior to this stage, mock ups of each desktop application page were required to proceed with the design process of the lightning network simulator tool. 

I used marvelapp, a web application tool to generate sketches and mock ups for my desktop application screens. This speeded up the development process focused on a pre-generated design for each screen.

### 2.1 Simulation tool
I needed an intuitive General User Interface to represent complex interaction and network behaviours in the most easiest way possible. Thus, the initial draft design for the simulation tool occupied the entire frame of the desktop application, attracting the entire attention to the simulation behaviour. The interaction from the user to the simulation was made by the toolbar, which is represented on the top of the frame, as a standard for desktop applications.

The final design concluded with a relative small sidebar on the right side of the frame were minimal information about the network configuration settings were displayed to the user, such as network balance, transactions or congested channels.

### 2.2. Analysis tool
Creating an efficient analysis of a lightning network simulation required a visual representation of the data obtained from the simulations results. Hence, I needed to implement a library to display charts and graphs when analysing each simulation. 

When a lightning network is successfully loaded and ready to analyze, channel capacities and node balances can be modified to create a different test case scenario. There a visual element to differentiate between channel capacities and node balances should be implemented. My initial design included colours and sizes to represent these modifications.

1. **Set node balances**. There are three option to visually represent the node balances:
* **Low**: Random amount between 0 and 200. Nodes are highlighted with red colour to represent the low balance as a visual warning.
* **Medium**: Random amount between 200 and 600. Nodes are highlighted with orange colour to represent the medium balance as a visual warning.
* **High**: Random amount above 600. Nodes are highlighted with green colour to represent the high balance as a visual warning.

2. Set Channel Capacities. There are seven option to visually represent the channel capacities.
* Low channel capacities. Channels which capacities are between 0 and 40. It has a single size.
* Medium channel capacities. Channels which capacities are between 40 and 70. These channels have 3 incremental sizes varying from each channel capacity in amounts of 10 to represent an extra width.
* High channel capacities. Channels which capacities are above 70. These channels have 3 incremental sizes varying from each channel capacity in amounts of 10 to represent an extra width.

There are three main option of analysis:
1. **Analyze channels.** When a lightning network simulation is performed after generating a transaction stress test what percentages of channels are congested and what are valid. This analysis is a valid constant to improve the routing mechanism when analysing routing.
2. **Analyze nodes.** Analyze the entire nodes map status, including balances, channels and transactions.
3. **Analyze routing.** Analyze the routing mechanism to highlight the selected path to deliver a set of transactions.


## 3. UML Diagrams
A UML Class Diagram was a helpful resource to develop the object-oriented development process.
![UML Class Diagram](https://github.com/whiteyhat/Lightning-Network-Simulation/blob/master/Simulation/src/main/resources/UML-Class-Diagram.png)
NEEDS A TEXT DESCRIPTION OF THE RELATIONS IN THE UML CLASS DIAGRAM
