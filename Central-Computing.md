# State Machine
### Description:
This is a Finite State machine that will be running on the BeagleBone Black. Essentially it will be the heart of the pod, responding to commands and regulating what happens in each phase of the competition. A finite state machine allows for precise control over what can happen when. **This is not a glorified `else if` or `case`**. This is a standalone class, with extendable states, actions, and transitions. Adding a state does not result in mom's spaghetti, and is the reason we will use it.
### Tasks:
* Design a C++ Finite State Machine class `fsm.h` and `fsm.cpp`

### Requirments:
* States: An operating mode
* Actions: What happens inside a state. Also, what cannot happen when in a given state.
* Transitions: What the next state can be, given the current state. In terms of [CS173](http://mfleck.cs.illinois.edu/building-blocks/version-1.3/state-diagrams.pdf): `F(current_state, data or command) --> next_state`. `F` is the transition function. It returns either Null (no state to transition to) or the next state to transition to given the current command or data. It should not be implemented exactly this way, but the idea is clear -- there is only a certain mapping of transitions between states.
* Clean start: `#include "fsm.h" ... fsm * pod_fsm = new fsm(...); ` Or similar, when running from `main.cpp` or calling method
* Easy(ish) to extend -- can add more states, transitions without overhauling entire class
* States/actions/transitions should __not__ be defined in `main.cpp` or calling method. Must be defined in `fsm.h` (in the form of some sort of enum, static map, or even a typedef) or `fsm.cpp` (inside the constructor).
* Public functions allowing:
  * Return current state, as a `string`
  * Pass in command, respond accordingly
  * Pass in data, respond accordingly
* Finite State Machine. Defined number of states and transitions
* Built in system to handle command events
* 
* blah

# Connection to XMEGAs
### Tasks:
* blah
* blah

# Rewrite Sensor Thread
### Tasks:
* blah
* blah

# Rewrite Server Thread
### Tasks:
* blah
* blah

# Create system to log data
### Tasks:
* blah
* blah

# Create simulation suite
### Tasks:
* blah
* blah

# Measure Network use
### Tasks:
* blah
* blah

# Measure Control latency
### Tasks:
* blah
* blah