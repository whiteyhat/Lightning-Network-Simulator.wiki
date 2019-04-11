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

### 2.1 Simulation Tool

#### Simulation interactivity

#### Routing accuracy

### 2.2 Analysis Tool

#### Simulation results using interactive charts

#### Static update when managing simulation inputs

