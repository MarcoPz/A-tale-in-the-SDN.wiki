My scenarios will be tested on a network composed like this:
Using the tree topology, it is possible to specify a large network. For example, a tree topology with a depth of 3 and a fanout of 4 would create 21 switches and 64 hosts (and one controller).

I ran the following command:

> $ sudo mn --topo tree,depth=3,fanout=4

Test the reachability:
> $ pingall

Control the network:
> $ wireshark
