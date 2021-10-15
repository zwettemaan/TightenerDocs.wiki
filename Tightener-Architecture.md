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
Separate from that, I would start a second open source project. It would be a Tightener-based InDesign DOM project.

I suspect I’ll be able to graft this onto the infrastructure used for ExtendScript – the InDesign DOM is not tied to just ExtendScript, it is also used for IDML, AppleScript and VBScript.

I suspect it might be feasible to write another layer for Tightener, and have Tightener living in the same realm as ExtendScript, IDML and AppleScript.

It would offer an alternate to the ExtendScript DOM, and it would also be a re-implementation of the features of APID ToolAssistant (aka Active Page Items), an InDesign plug-in that I wrote long time ago, in the InDesign CS days.

Node.js Tightener Wrapper
For language support, I’d start with a Node.js Tightener node.

This would also form the basis of a node for external communications – we can implement such node using Node.js (or whatever language we choose).

Illustrator and others apps
Once that works, I’d look into getting the same for Illustrator, taking inspiration from the features I had in my AIntrospector plug-in.

Other apps can follow – as the project will be open source, other people could pick up building Tightener-based plug-ins for other apps (e.g. QuarkXPress, Adobe Premiere, Scribus, ImageMagick,…).

Active Page Items
Active Page Items is old and crusty and weird, but even after all these years it offers automation features that InDesign ought to provide, but does not.

For example: creating adornments on page items, or events that fire when individual page items are modified, compiling scripts into encrypted gobbledygook, and handle licensing and demo versions of compiled scripts to help monetize scripts.

Active Page Items has a number of problems that make maintaining it cumbersome.

Each time Adobe releases a new InDesign version, getting everything to compile and link is not fun.

One problem is that it is a monolithic plug-in, like a Swiss Army knife. If one thing breaks, everything is broken.

Another problem is that it relies on third party libraries like OpenSSL, urdl, boost, zlib.

As various dependencies change over time, getting it all to work together is not straightforward.

Tightener API implemented in C++ first
The first implementation of the Tightener API would be written in C++ so it can be compiled ‘into’ various plug-ins as well as in stand-alone applications.

If for some reason C++ cannot be linked into a target environment, the Tightener API can be re-implemented in any other sufficiently powerful computer language.

DOM plug-ins
The Tightener C++ API can be compiled into various plug-ins.

Each of these plug-ins would provide access to a small part of the host app’s DOM.

Rather than have a single plug-in do ‘the whole DOM’, I feel it would be better to have many plug-ins, each doing ‘a bit of the DOM’.

That way, the task of creating these plug-ins can be divvied out and shared amongst multiple contributors.

Some plug-ins could tie into the existing scripting architecture (e.g. InDesign’s) so it should be easy (relatively speaking) to mirror what is available in InDesign ExtendScript.

Core ideas
Provide a dependable way for scripters to access one or more DOMs inside of the Creative Cloud (and other) apps.
Reduce our exposure to breaking changes made by Adobe.
Open Source: this needs to be done fairly quickly, and trying to do it as a one-man band will most probably fail. By making it open source I might be able to rile up enough manpower to get this done before Adobe kills us all.
Separation of concerns: avoid working on stuff that can be done another way, outside of Tightener. Essentially, all Tightener would do is provide an IPC socket into an app-to-be-automated.
Tightener would provide just ONE low-level API, i.e. just an IPC socket. No other protocols.
Additional protocols and languages are considered out of scope, but can easily be provided by creating wrappers around Tightener. These wrappers talk to Tightener via IPC, and provide additional ways to interact with the app-to-be-automated
– WebSocket wrapper
– HTTPS wrapper
– Python wrapper
– JavaScript/NodeJS wrapper
– Xojo wrapper
…
The Tightener API defines an asynchronous message protocol, somewhat similar to how AppleEvents work on Mac OS X.
Multiple Tightener APIs need to interact with one another – e.g. there could be a single ‘main’ Tightener API running on a computer as a standalone application. This core monitor would then interact with a collection of Tightener APIs running in multiple plug-ins in the host apps being automated.
The scripter’s scripts would interact with the ‘main’ Tightener API which would then act as a go-between to the in-plugin Tightener APIs.
The Tightener API C++ implementation should be reliant as little as possible on third party libraries. This to avoid version conflicts. E.g. when Adobe decides to change the Boost version number or the ICU version number used in InDesign, that should not affect a plug-in which uses the Tightener code.
Asynchronous Message Passing
Through the Tightener API, you can send messages (‘Commands’) with a data payload to some targets.

Targets can be anything in the collected DOMs: an app, a document, a box on a page, a character style, some construct specific to the app being automated, some feature in some plug-in,…

The message will be processed, and some time later, a reply will be returned.

Targets can be defined by using descriptors.

Descriptors can be either specific or non-specific.

Specific: ‘page item with ID 123 in document ‘/Users/kris/Documents/bla.indd’

Non-specific: queries into one or more apps and/or document – e.g. ‘all frames with a blue background in all of the currently open documents’. They could even span multiple apps, e.g. ‘quit all open Adobe apps’.