### First steps:
I started this path of knowledge within the world of the SDN, i immediately understood the enormous possibilities of this emerging technology.

I began to take the first steps trying to accurately document what the SDN was and trying to understand the relative differences and the various advantages compared to a traditional approach to networking.

To deepen and better understand these concepts see: [Introduction to the sdn](https://github.com/MarcoPz/A-tale-in-the-SDN/wiki) and [Comparison between the traditional approach and the sdn](https://github.com/MarcoPz/A-tale-in-the-SDN/wiki/Traditional-Vs-SDN).

### Mininet:
Immediately afterwards I was advised to develop the first experiments on this very powerful tool: [Mininet](http://mininet.org/).

Like the slogan itself "_An Instant Virtual Network on your Laptop_" it is able to create a realistic virtual network, running real kernel, switch and application code, on a single machine (VM, cloud or native), in seconds, with a single command.

The best way to learn how it works is to do this: [Tutorial](http://mininet.org/walkthrough/)
After getting familiar with mininet, it was time to start approaching my goal and the first thing to do was to create my own customized network, to do this advice the consultation of: [Mininet Python API Reference Manual ](http://mininet.org/api/annotated.html).

And here I was able to build my script that builds my network topology, you can find the image of my network here [See under "My goal" section](https://github.com/MarcoPz/A-tale-in-the-SDN/wiki) while the code [Scenario1.py](https://github.com/MarcoPz/A-tale-in-the-SDN/blob/master/Scenario1.py).

I decided to perform some experiments on my large network just created. So I fell into the professional network systemist and I imagined to add a web server to the network and make connections from some hosts within it. This gave rise to: [Scenario2.py](https://github.com/MarcoPz/A-tale-in-the-SDN/blob/master/Scenario2.py)

Another idea was to try to connect several hosts to one in particular through the TCP protocol, ie imagining a TCP server-client application scenario. You can view the script here: [Scenario3.py](https://github.com/MarcoPz/A-tale-in-the-SDN/blob/master/Scenario3.py)

When dealing with large networks, it is very convenient to have an automatic script that performs various tests.
How to see the reachability of all nodes, note if all the hosts can successfully complete the ping between them or see all the interfaces automatically of the nodes that make up the network. To do this I created: [Scenario4.py](https://github.com/MarcoPz/A-tale-in-the-SDN/blob/master/Scenario4.py)

### Mininet-WiFi:

I felt ready enough to face more difficult problems. I thought that to make sure that my network was as close as possible to a real one had to have wifi connectivity. 
I realized the first mininet limit.. this feature was not available in mininet. So I started searching the internet for a solution to this problem, and I discovered: Mininet-WiFi.

Mininet-WiFi is a fork of Mininet which allows the using of both WiFi Stations and Access Points. It only add wifi features and you can work with it like you were working with Mininet. [Mininet-Wifi](https://github.com/intrig-unicamp/mininet-wifi). Thanks to mininet wifi I managed to have the possibility to introduce access points and stations within my network. [Scenario5.py](https://github.com/MarcoPz/A-tale-in-the-SDN/blob/master/Scenario5.py)

And now? If I want something more advanced? How can I add a database to my network? How can I add a firewall? Add a load balancer? Introducing..

### ..OpenFlow Controllers:

An OpenFlow Controller is a type of SDN Controller that uses the OpenFlow Protocol. SDN Controllers can simplify network management, handling all communications between applications and devices to effectively manage and modify network flows to meet changing needs. 

In particular, OpenFlow Controllers create a central control point to oversee a variety of OpenFlow-enabled network components. The OpenFlow protocol is designed to increase flexibility by eliminating proprietary protocols from hardware vendors.

Some of the most important are:
* [POX](https://github.com/noxrepo/pox)
* [OpenDayLight](https://www.opendaylight.org/)
* [RYU](http://ryu.readthedocs.io/en/latest/)
* [FlowVisor](https://github.com/OPENNETWORKINGLAB/flowvisor/wiki)
* [Floodlight](http://www.projectfloodlight.org/floodlight/)
* [Beacon](https://openflow.stanford.edu/display/Beacon/Home)
* [OpenvSwitch](https://en.wikipedia.org/wiki/Open_vSwitch)
* [Ravel](http://ravel-net.org)

Thanks to these we can create more advanced projects.

An experience I had was creating a firewall with RYU. I wanted to create a firewall and i implement it in a simpler network topology to take the first steps. The code is commented in such a way as to understand how the firewall behaves, how to add the entries inside it and how to enable them. [Scenario6.py](https://github.com/MarcoPz/A-tale-in-the-SDN/blob/master/Scenario6.py).

I have not done any experience in Ravel, but I noticed it and consider it a very powerful tool as it uses a standard SQL database to represent the network.
In Ravel, the entire network control infrastructure is implemented within a SQL database, abstractions of the network take the form of SQL views expressed by SQL queries that can be instantiated and extended on the fly.
I hope this has intrigued you and I hope you want to deepen its use so I leave you this:[Ravel tutorial](http://ravel-net.org/walkthrough).

### End? NO, it's just the beginning!

So ends my first trip into the world of the SDN but I hope that, taking advantage of my experience, may be the beginning of yours.
Feel free to expand, share and use my project.
I hope this can stimulate your thirst for knowledge, thanks for coming here, I hope you enjoyed my project!

