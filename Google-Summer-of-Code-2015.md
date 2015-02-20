The following page describe the project ideas that students can develop with our mentors and community in general. Keep in mind that for us the communication is a fundamental key and when applying you have to be very detailed about how do you plan to approach the project.

Please review the skills required for each project, if you have any doubt please reach us on our [Mailing List](https://groups.google.com/forum/#!forum/fluentd), we are pretty open to discuss the ideas and comments are always welcome.

If you have your own idea for our organization, please let us know. Once you propose it, our mentors team will evaluate and get back to you with some feedback, but always keep in mind that the ideas proposed here are our priority based on our community feedback.

# Who should apply ?

We look for motivate students who want to learn and improve their hard and soft skills. Google Summer of code it's not just about programming, but also about communication and integration with the community. Our project is widely used, we have more than 200.000 downloads and our expectation is that you deliver a high quality work. This is challenging and you should receive all our support, if you feel you are the right one please apply, we encourage all motivated people to join us.

# Project Ideas

## Fluentd UI

__Difficulty__: medium

__Tags__: C Ruby, Ruby, JSON, Web Services

__Description__

the [Fluentd](http://fluentd.org) data collector program is a complete command line service, but there are some cases where a UI is required to handle multiple instances and perform complex configurations. Fluentd support many type of inputs and output data and recent version support specific filters to alter the data content. Having a UI aims to simplify the general overview of the Fluentd service instance.

This project requires a complete implementation of a Fluentd UI based on Ruby language with the following requirements:

 - Handle Fluentd configuration schemas (sources and matches).
 - Import Fluentd library and perform basic administration tasks such as start, stop, restart.
 - Import and Export configuration to different formats (e.g: JSON)
 - Templates support: templates aims to simplify the configuration when connecting with different services sush as Logstash, MongoDB, Elastic search. The number of templates and details will be defined later, the important idea is the engine to handle that capability.
 - On the design part, it must use Twitter Bootstrap and be Mobile friendly. 
 - The complete implementation must use Ruby libraries and cannot use sources that are not part of the Ruby ecosystem

## C# Logger Library

__Difficulty__: medium

__Tags__: C, C Ruby, Documentation, Markdown, Networking

__Description__

[Fluentd](http://fluentd.org) is not just a data collector, it's also a complete ecosystem where different tools for different targets are provided. At the moment there is a missing component that we aim to implement: the __C# Logger Library__. 

The student applying to this project, requires previous knowledge of C# language. The Library must be full documented and contain several examples of the usage to demonstrate it capabilities. The required features are the following:

 - The core library must support the [MsgPack](http://msgpack.org) format, binary communication with Fluentd is fundamental for performance and network bandwidth reduction reasons. 

 - Library must be capable to perform network operations with the main [Fluentd](http://fluentd.org) service, it needs to support TCP_FASTOPEN options for Linux and offer KeepAlive persistent connection feature.

 - On the networking side, it must be capable to handle lost connection issues and detect latency problems, offering a set of callbacks to notify and let the caller take decisions over that.

 - Thread Mode Engine: this optional mode, aims to let the developer start a logger instance that runs in a service mode, it needs to be asynchronous and use lock-free features when handling global data structures.

 - Documentation: the library must be fully documented and with examples as stated before. This topic is fundamental for it adoption.

## Fluentd Core Profiling stack

__Difficulty__: Hight

__Tags__: C, C Ruby, Valgrind, pprof, Kcachegrind

__Description__

Despite [Fluentd](http://fluentd.org) is a very fast log collector made in C Ruby, sometimes  third party plugins for _inputs_ or _outputs_, may affect it performance. We aim to implement a preventive mechanism where [Fluentd](http://fluentd.org) uses can detect these easily and perform performance reports with real data. 

The profiling stack project for [Fluentd](http://fluentd.org), needs to add the following features to the core product:

 - Be able to be activated on runtime: think about a service which is running in Production and is facing a low latency when processing thousands of events. On that case let the user to activate the profiling mode and gather some statistics for a fixed amount of time. It activation is on-demand, it would never need a restart.

 - Profiling for our context means gather metrics and timings associated to key calls of the stack. This cover from the Networking inputs, Routing, Filtering and Outputs. The software must be able to report where the bottleneck is. 

 - The output data needs to be compatible with common formats, one example is the _Valgrind_ format through the __callgrind__ tool.

This is a very hard project and before to apply for it the student needs to understand the [Fluentd](http://fluentd.org) internals, the suggestion is to write some __Input__ and __Output__ plugins, as well play with different configuration schemas. It needs good research skills.

## Fluentd Cluster mode

__Difficulty__: High

__Tags__: C, C Ruby, Networking, TCP, High Availability, Cluster techniques

__Description__

A [Fluentd](http://fluentd.org) cluster mode aims to add the feature that each instance can talk to each other and behave like a full cluster. The expectations is that a [Fluentd](http://fluentd.org) cluster can support the following features:

 - Auto Balancing: as a data collector, the common load and input data may be high. The Auto balancing mode aims to be aware about Fluentd neighbors and delegate the processing requirements to them. This can be done through different balancing options metrics and criteria such as: last recently used, less overloaded service. 

 - Fail over: a connection should never fail, if some connection cannot be handled because our slaves (or delegated) services are not alive, perform buffering from that request and re-try once the service get aware about some service instance that can fullfill the requirement.

 - Master/Slave: the Fluentd instances can be _Master_ or _Slaves_, also a master have the capability to switch a Slave mode.

 - Remote configuration: a master node must be able to push a configuration to a slave. The slave must be able to disable old configuration rules and apply the new ones without discard any active connection. This is a hard requirement and adds a lot of complexity.

The cluster mode project requires the student to know about Networking and TCP in general. The design and architecture of the implementation of this project needs to take in consideration all requirements described and be open enough to be extended as required.

All messaging between the Cluster nodes must use the [MsgPack](http://msgpack.org) data format, that means that you aim to implement a __in_cluster__ input plugin and implement the cluster language on top of that. 