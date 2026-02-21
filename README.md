*This project has been created as part of the 42 curriculum by jhenriq2.*

## Description

**NetPractice** is a networking training project from the 42 curriculum designed to help students understand the fundamentals of computer networks through practical exercises.

The goal of this project is to configure and validate small-scale networks by solving a series of levels using a visual interface. Each level focuses on essential networking concepts such as TCP/IP addressing, subnet masks, default gateways, routing, and communication between hosts across different networks.

By completing this project, students gain a solid foundation in how devices communicate within and across networks, preparing them for more advanced system and networking topics.

## Instructions

### Running the Training Interface

NetPractice is a browser-based training tool.
Open the training interface by launching the index.html file in a web browser.
The project consists of 10 levels.
### Resources

### TCP/IP adressing
TCP/IP is the fundamental communication model used in modern networks. In NetPractice, IP (Internet Protocol) addresses are used to uniquely identify hosts.
TCP/IP concepts help understand how data is routed between devices across different networks.

### Subnet masks
The subnet mask separates the network part of an IP address from the host part. Understanding subnet masks allowed proper configuration of devices so they belonged to the same subnet and could communicate.

### IP addresses
An IP address identifies a device on a network. CIDR notation (e.g. /20, /24) defines how many bits belong to the network and how many to hosts. This was essential to correctly determine network ranges, valid hosts, and broadcast addresses.

### Default gateways
The default gateway is the router interface that allows a host to communicate with devices outside its local network. In NetPractice, incorrect gateway configuration often caused communication failures between networks.

### Routers and switches
Switches operate at Layer 2 and forward frames within a local network, while routers operate at Layer 3 and connect different networks together. This distinction was crucial when designing functional network topologies.

### OSI model layers
The OSI model provides a layered approach to networking. NetPractice mainly focuses on Layer 3 (Network layer), helping reinforce how IP addressing and routing work in practice.


A configuration is considered valid when all devices can communicate correctly according to the level requirements.

Submission Requirements

You must submit 10 exported configuration files, one for each level.

All exported configuration files must be placed at the root of the Git repository.

Some AI resources were used during this project to clarify networking concepts such as subnet masks, IP addressing, routing behavior, and OSI layers.
All configurations, reasoning, and final solutions were manually implemented and validated by the student.