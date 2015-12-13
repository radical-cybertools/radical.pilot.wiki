
The RP architecture centers around the notion of components:

* Component: software entity which can be instantiated with one or more instance, each independently performing state progressions on individual `Units` and `Pilots`

RP has three major software modules which manage such components (component managers): 

* `UnitManager` (`UMGR`)
* `PilotManager` (`PMGR`)
* `Agent`

All three manage various components for the purpose of implementing the RP state models.  `PMGR` components implement the `Pilot` states, `UMGR` and `Agent` components implement `Unit` states.

Components enact one specific pilot or unit state each.  The component's name reflects what module owns the component, and what state is enacted.  For example, the `AgentStagingInputComponent` is owned by the `Agent`, and enacts the `AgentStagingInput` state.

A component is implemented as a relatively self contained and stateless process.  It has a number of input and output ports.  On its input ports, it receives a `Unit` or `Pilot` in a certain well defined state.  After enacting the state specific to the component, the `Unit` or `Pilot` is pushed to the output port.

The communication of `Units` and `Pilots` between components is asynchronous, ie. `Units` and `Pilots` can live for some amount of time between components.  They are then in a `PENDING` state.  For example, a `Unit` waiting to be picked up by the `AgentStagingInputComponent` (which enacts the `AGENT_STAGING_INPUT` state) will be in the `AGENT_STAGING_INPUT_PENDING` state.


---

## What is a State?

We consider a state to be a name for a certain relationship of an entity with its environment.  For example, the `AGENT_STAGING_INPUT` state of a `Unit` describes when the `Agent` performs some input data staging in behalf of the a `Unit`.

One could define states in any granularity.  We define the granularity so that

* all states usually traversed by all `Units` and `Pilots` (apart from abnormal states);
* all states are related to a specific and well defined software component (in the wider sense) enacting that state.

