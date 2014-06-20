!!Draft

##Workflow

An experiment is described by the __workflow__. Workflow is constructed from __blocks__ ( graph nodes) and __data bindings__ (graph arcs) between block __outputs__ and __input ports__. 

##Scope

From the abstract point of view, __scope__ encapsulate a workflow graph (DAG). __Meta blocks__ create sub-scope which create space to define sub-workflow.  Sub-scope owner controls execution of sub-workflow. Thus scopes creates hierarchy.

##Scope variables

Most of the blocks produces variables. Each variable has __data type__ and assigned to the particular scope.
Variable can be bound to the input port of the complimentary data type it is __visible__ by the target port block.
### Visibility 

Each blocks lies in some scope. Most general one __root__ is created by experiment. Nested scopes are created by *meta* blocks like cross-validation. 

If block provides a variable it is *visible* in the block scope and any nested sub-scope.
User can bind variables *visible* to the input ports. 


## Execution
Three options:

1. Run single non-meta block
1. Run entire experiment ( or run global scope)
1. Run some meta-block (or run sub-scope)

The main addition of V2 is to introduce __scope execution token__. New token should be issued when some scope begins to execute. Changeable block parts and output variables should unique for pair (Experiment, Token).


***

#Data models

### Scope
Simple handle to scope
* scope_name
* parent experiment id
* owner block uuid or None for __root__ scope

### Scope Variable
Scope variables represent results of block execution.
* parent block
* parent scope
* execution token or None for prototype
* variable name
* variable type
* readiness state
* variable itself ( metadata and payload) according to the data type

### Block
Blocks is surely the most complex entity in the miXGENE system. Here we split it into the 3 parts:
#### Static definition
* methods ( including block actions)
* State machine, which defines which action can be applied
* any other static properties


#### User defined configuration
* Dynamic input ports
* Block parameters mutated into input ports
* Data bindings
* User provided parameters values
* Produced scope variables

#### Runtime configuration
* FSM state 
* Block field changeable by its methods (but without the user access)
* execution token or None for prototype

***

