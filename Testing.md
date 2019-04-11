Testing the lightning network simulation tool was a key process to assert the performance, goodness and conditions of internal functions to deliver a high-quality simulation and analysis tool. The tests implemented in the lightning network simulator are:

#### Automated tests
1. **Unit test**. Automated tests using the JUnit test framework.
2. **UI tests**. UI tests using the JUnit test framework.

#### Manual tests
3. **Case test**. Manual case test using Excel sheets to replicate cases.

# 1 Unit Tests
Unit testing involves breaking the lightning network simulator into sections and subjecting each piece to a series of tests. The 2 subjects to test are the analysis and simulation tool. 

## 1.1 Simulation Tool
Unit testing was fundamental to determine singular processes in the simulation tool to provide the network map, create, load and simulate a network as well as route transactions through channels.

### 1.1.1 Create a network map
Creating a network map involved using the correct network data model syntax to read and write simulation inputs. Thus, I implemented a unit test to assert the expected inputs when creating a network map were equal to the network map outputs once is created. 

Test code is represented below:
```
        @Test
	public void createNetworkMap() {
		NetwrokMapGenerator network = new NetwrokMapGenerator(40, 3);
		System.out.println("Creating network map using the network data model syntax");
		network.createNetwork();
		System.out.println("Network Map created");
		assertEquals(40, network.getNodeSize());
		assertEquals(3, network.getChannelsPerNode());
	} 
```

### 1.1.2 Create and load a network simulation
Loading a network required to create a network using the network map and input for the channel and node inputs. Once the network map is created an object entity to load the network into the simulation must be created. Next, the load object entity automatically loads a network if finds a network map. Therefore, asserting the expected outputs from the simulated network against the inputs used to generate the network map checks the integrity the loading functions.

Test code is represented below:
```
@Test
	public void LoadNetworkSimulation() {
		System.out.println("Creating network map using the network data model syntax");
		NetwrokMapGenerator network = new NetwrokMapGenerator(40, 3);
		System.out.println("Network Map created");
		network.createNetwork();
		System.out.println("Loading network map into the simulation");
		Load load = new Load();
		System.out.println("Network loaded into the simulation");
		assertEquals(40, load.getNodes().size());
		assertEquals(3*40, load.getChannels().size());
	}
```
### 1.1.3 Route transactions

## 1.2 Analysis Tool
Unit testing was required to determine singular processes in the analysis tool to evaluate the management of simulation inputs as well as the exporting process of the simulation results.

### 1.2.1 Manage input simulations
The management of the simulation inputs requires to create, load and display a simulated network. Next, the internal process of managing the simulations inputs is based on updating and saving the network map. Therefore, replace all of the node balances and channel capacities displayed in the simulated network for testing inputs and assert those against the expected outputs when updated.

Test code is represented below:
```
@Test public void ManageInputSimulations() {
		System.out.println("Creating network map using the network data model syntax");
		NetwrokMapGenerator network = new NetwrokMapGenerator(40, 3);
		System.out.println("Network Map created");
		network.createNetwork();
		System.out.println("Loading network map into the simulation");
		Load load = new Load();
		System.out.println("Network loaded into the simulation");

		System.out.println("Displaying simulation");
		GUI gui = new GUI(load);

		System.out.println("Testing balance inputs from simulation");
		gui.setBalances(3,3);
		for (Node n : load.getNodes()) {
			assertEquals(3, n.getBalance());
		}
		System.out.println("Balance inputs tested");

		System.out.println("Testing capacity inputs from simulation");
		gui.setCapacities(5,5);
		Double test = 5.0;
		for (Channel c : load.getChannels()) {
			assertEquals(test, c.getCapacity());
		}
		System.out.println("Capacity inputs tested");

	}
```

### 1.2.2 Export simulation results


# 2 UI Tests
UI testing involves checking certain UI components are well positioned, existing or visible. This type of testing was required to check the visibility of some UI components in the lightning network simulation such as channels or nodes.

## 2.1 Simulation Tool

### 2.1.1 Display a network simulation

### 2.1.1 Toolbar options

## 2.2 Analysis Tool

### 2.2.1 Representation of simulation results 

# 3 Case Tests
Case testing involved a specification of the inputs, conditions, and expected results for the testing fields of the lightning network simulator. The type of testing was more slightly more complete and, hence, with a higher degree of complexity to implement and compute than the automated unit or UI tests. 

An excel sheet containing the information about executing conditions, expected results and inputs were used as the test workbench to complete case tests while using the lightning network simulator.
## 3.1 Simulation Tool

### 3.1.1 Simulation interactivity

### 3.1.2 Routing accuracy

## 3.2 Analysis Tool

### 3.2.1 Simulation results using interactive charts

### 3.2.2 Static update when managing simulation inputs

