## Abstract

Bitcoin is an open-sourced peer-to-peer electronic cash system. The maximum transaction capacity is 7 transactions per second on its best-case scenario. This is a relatively low number in comparison with the current transaction processing from commercial standards such as visa, performing 24 000 transactions per second.

The lightning network protocol emerges as a solution to overcome this problem. The protocol is a second layer protocol to leverage the power of blockchains currencies like Bitcoin. The architecture of the protocol is composed of bidirectional payment channels to allow the creation of microtransactions within the bitcoin network while being off-chain. 

This project is a simulation of the lightning network to showcase the current challenges on the routing mechanisms and address solutions to improve it. As part of the research involved, a qualitative and behavioural analysis of the network topology is performed by simulating different scenarios of the lightning network. Lightning Network Simulation is a desktop application. This simulation tool enables to run simulations of the [Lightning Network Protocol](http://lightning.network/) or any payment channel network with a similar architecture. 

## Assumptions
The simulation tool takes assumptions over the network status and the underlying protocol to allow the creation of lightning network simulations fast, easy and frictionless. Here there are some assumptions:
1. The underlying protocol exists and therefore, the protocol stack layer is implemented.
2. The lightning network simulation tool assumes all the nodes in the network are synced. Thus, When creating a lightning network there is no need to wait for the nodes to sync or create channels.

## Objectives
* Create a minimum simulation tool able to create, load and save mesh networks.
* Create an event-based simulation tool able to view, analyse and compare mesh networks.
* Create the Lightning Network on top of the simulation tool.
* Simulate the lightning network topology behaviour under different network scenarios.
* Analyse, compare and propose a solution(s) to improve the current routing mechanism.

## Background
1.1	Background
My interest in networks started in 2015 when I first read about Bitcoin. Since then, I have always been researching in my free time whenever I had a chance. During the beginning of summer 2018, I found a solution to the famous Bitcoin scalability problem, called lightning network. I read the Lightning Network paper from Joseph Poon and Thaddeus Dryja and jumped into practice. 

I created a lightning progressive web application focused on micro-transaction for games. While doing this personal project I was self-learning skills about web development and distributed off-chain networks. Nowadays, what started as a personal project to implement an application lightning network protocol became a for-profit venture and a gaming reference in the Bitcoin industry.

My passion and enthusiasm about the lightning network protocol brought me to contribute to the lightning development and adoption by contributing to proposed solutions such as LNURL-RFC, a bech32-encoded HTTPS query string to leverage the power of lightning network clients.

## Analysis
Bitcoin is a peer-to-peer decentralised cash system. With no central point of control/failure, it uses a proof of work consensus mechanism to avoid the double spent issue and the Byzantine general problem. Transactions are stored in the bitcoin network in the format of blocks. To be confirmed, a block is completed when reaches 10mb. When a block is completed is sealed with a timestamp from its parent block and a new block is generated, creating a blockchain. The maximum transaction processing capacity is 7 transactions per second.

The block size limit resulted in a bottleneck effect, creating an increased transaction fee and delayed processing of transactions. The lightning network protocol emerges as a proposal to overcome these technological barriers.

# Process
The development process model used to develop the Lightning Network Simulation was FDD (Feature-Driven development). Initially, I created an overall model containing notes that concluded as a feature list divided into sets and subject areas. The main subject areas were:

* Simulation tool
* Lightning Network
* Analysis and comparison
* Routing 

The simulation tool subject was composed of UI components to enhance intuitive user experience. The Lightning network subject had the minimum requirements to simulation a realistic behaviour of the protocol using the simulation tool. Analysis and comparison of the Lightning Network Simulation had UI elements to display charts, graphs and statistics about the behaviour and topology of the simulation. The routing subject included a minimum replication of the current model to route transaction using a similar implementation of the Gateway Border Algorithm and a proposal routing solution(s) to overcome the friction with the current model. 




