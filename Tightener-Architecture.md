# The Tightener API

Tightener provides the low-level ‘glue’ to communicate between nodes.

The Tightener API is like Adobe Bridge (the protocol, not the application).

For the Tightener project I've borrowed ideas from Adobe Bridge, AppleEvents, Node/JS, Python...

Tightener is written in plain C++ 11, and has no external dependencies. It can be compiled into standalone apps and into plug-ins.

## Nodes

Each application, process, or plugin which embeds the Tightener API is called a _node_. 

One app could host multiple Tightener nodes - e.g. InDesign could have multiple Tightener-enabled plug-ins and each one would be a separate Tightener node.

The Tightener API allows message passing between nodes by way of unidirectional IPC/named pipes.

For two Tightener nodes to interact directly, they need to be on the same computer.

Remote nodes cannot interact directly because Tightener has no networking functionality. 

For remote nodes to interact, we need to set up two or more _gateway nodes_. These nodes handle the connection between the two computers. 

Tightener knows how to use these _gateway nodes_, but it does not know _how_ these nodes work their magic and get the data across.

Tightener can be integrated into applications, plug-ins, Node/JS scripts, Python scripts... and once it is integrated it allows nodes to interact via message passing.

## One Named Pipe Per Node

On a single workstation, we would have a number of active Tightener nodes, each encompassing a number of services.

We might have an InDesign node, an InDesign 'plug-in' node, an Illustrator node, a Coordinator node...

On each computer, there is a single 'central' Tightener node, the _Coordinator_. 

This node is the switchboard which ties all other nodes together.

Each active node will create or re-create a single named pipe, and it will read and monitor this pipe.

The only node allowed to delete named pipes is the _Coordinator_.

Other nodes on the workstation communicate via the central node by way of unidirectional IPC (InterProcess Communication)/named pipes.

A node will advertise its presence by (re)creating a named pipe in a predetermined location.

The _Coordinator_ monitors the appearance of these pipes and will 'ping' any new node it discovers. 

The _Coordinator_ also tracks which nodes are alive or dead. 

If a node does not respond in a timely manner, the _Coordinator_ will delete the associated named pipe.

If and when the missing node is restarted, this pipe will be re-created by the newly started node.

Scripts are written in whatever language we desire, and use ‘their’ Tightener node to communicate with the app or plug-in nodes.

## Services

Each Tightener node embeds one or more 'services'. 

Tightener does not use multi-threading. Tightener services are cooperative multitaskers. 

Interaction between Tightener nodes is implemented by message passing between services. 

Two services can interact via Tightener - whether they are embedded in the same node, embedded in two different nodes on the same machine, or embedded in two nodes on two remote machines.

Some services are very simple: there is a 'null' service which serves as a bit bucket, a 'ping' service which reflects anything sent to it back to the sender.

## DOM Services


InDesign DOM

