# How to deploy and use RP on LRZ's Supermuc

We recommend to use the `devel` branches of the radical stack.

Supermuc is neigh impossible to be used from a remote site at this point, and is also difficult to use from its login nodes, due to stringent firewall restrictions and complex system setups:

  * outgoing connections are filtered by *target port numbers* and are generally not allowed.
  * outgoging ssh connections are only allowed to pre-registered IP addresses, and only from `login07` and `login08` login nodes.  
  * job submission is only allowed from from certain login nodes, as listed below:

| Login Node      | Compute Nodes         |
| --------------- | --------------------- |
| `login0[34567]` | phase 1 thin nodes    |
| `login0[1,2]`   | phase 1 fat nodes     |
| `login2[123]`   | phase 2 Haswell nodes |




