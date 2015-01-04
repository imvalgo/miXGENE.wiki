#Draft

Goal: Split Block FSM into the two independent state machines.
__User__ part is not affected by _execution token_.

## User actions
- Block configuration: enter parameters, link inputs, do data annotation.
- Compute scores/visualization.
- Run block. Do we really want this? Let's forget about it for now. And only run

Reserved states:
- __modified__  - indicates that block is being configured by user, also initial state
- __ready__ - block is in the valid state for auto execution
- __running__ - block is being executed at least for one execution token


## Auto execution actions
Deterministic flow, we can draw FSM with exception handling. 

Reserved states:
- __notready__ - execution is impossible, during user configuration and after error occurence
- __ready__ - can start execution
- __done__ - execution was successful


We should also define partial bi-directional relation between states in this two FSMs:
1. All _User_ states except __ready__ => _Auto execution_ __notready__
2. _User_ __ready__ <--> _Auto execution_ __ready__
3. _Auto execution_ [__notready__, __done__] => _User_ __modified_

