Welcome to the tec wiki!

# Core Principles:
## Messaging
* [[CommandSystem]]
 * Used to modify system states. Can be thought of as **input**.
 * Sent to a specific system and are in the form of a function object.
 * Queued for processing when a system enters a write-safe state. 
* Events
 * Used to notify of input or system event. Can be thought of as **output**.
 * Systems subscribe to various event types. 
 * All systems that are subscribed to that event type are notified when an event occurs.
 * Queued for handling when a system enters a write-safe states.

## Component Entity System
Components can be accessed directly via the central component storage for iteration over all components of a type, or indirectly through the [[Entity Interface]] which is just a thin wrapper over the central component storage with an entity id property.

Component state changes are done via [[ComponentUpdateSystem]] which stores update lists for future frames, and only applies changes to the central component storage during an update cycle.