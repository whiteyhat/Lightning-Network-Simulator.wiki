## 1. Overall Architecture
The design of the lightning network simulation is based on different modules but all of them following an Object-Oriented design. Each module is responsible to provide an essential feaeture during the simulation and the analysis of it. The main modules to be designed were:
* Analysis module. This included charts and graphs to represent the results of each simulation visually and therefore, reinforce the analysis comparision.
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

There are three main option of analysis:
1. **Analyse channels.**
2. **Analyse nodes.**
3. **Analyse routing.**

## 3. UML Diagrams
