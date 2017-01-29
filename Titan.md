# How to deploy and use RP on ORNL's Titan

We recommend to use the following branches of the radical stack:

* radical.utils: `devel`
* radical.saga: `feature/osg-optimization` 
* radical.pilot: `feature/split_module_2`

## Remote Usage

You will need a security token to connect to Titan, and need to enter a token generated number for each connection.  Since RP currently opens many connections to any target resource, this makes it impractical to use Titan remotely via RP.  We instead recommend to deploy the Radical stack on the Titan headnode, and to run your RP application from there.

