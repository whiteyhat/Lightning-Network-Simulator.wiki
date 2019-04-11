Testing the lightning network simulation tool was a key process to assert the performance, goodness and conditions of internal functions to deliver a high-quality simulation and analysis tool. The tests implemented in the lightning network simulator are:

#### Automated tests
1. **Unit test**. Automated tests using the JUnit test framework.
2. **UI tests**. UI tests using the JUnit test framework.

#### Manual tests
3. **Case test**. Manual case test using Excel sheet to replicate cases.

## 1 Unit Tests
Unit testing involves breaking the lightning network simulator into sections and subjecting each piece to a series of tests. The 2 subjects to test are the analysis and simulation tool. 

### 1.1 Simulation Tool
According to the design specification, the implementations to test were

#### Create a network map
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

#### Create and load a network simulation

#### Route transactions

### 1.2 Analysis Tool
According to the design specification, the implementations to test were

#### Manage input simulations

#### Export simulation results

## 2 UI Tests
UI testing involves checking certain UI components are well positioned, existing or visible. This type of testing was required to check the visibility of some UI components in the lightning network simulation such as channels or nodes.

### 2.1 Simulation Tool

#### Display a network simulation

#### Toolbar options

### 2.2 Analysis Tool

#### Representation of simulation results 

## 3 Case Tests
Case testing involved a specification of the inputs, conditions, and expected results for the testing fields of the lightning network simulator. The type of testing was more slightly more complete and, hence, with a higher degree of complexity to implement and compute than the automated unit or UI tests. 

An excel sheet containing the information about execute conditions, expected results and inputs were used as the test workbench to complete case tests while using the lightning network simulator.
### 2.1 Simulation Tool

#### Simulation interactivity

#### Routing accuracy

### 2.2 Analysis Tool

#### Simulation results using interactive charts

#### Static update when managing simulation inputs

