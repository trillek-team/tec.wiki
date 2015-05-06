Welcome to the tec wiki!

# Core Principles:
***
## Messaging
* Commands or actions
 * Used to modify system states. Can be thought of as **input**.
 * Sent to a specific system and are in the form of a function.
 * Queued for processing when a system enters a write-safe states. 
* Events
 * Used to notify of input or system event. Can be thought of as **output**.
 * Systems subscribe to various event types. 
 * All systems that are subscribed to that event type are notified when an event occurs.
 * Queued for handling when a system enters a write-safe states.

## Component Entity System
Components are accessed directly via ComponentStore for interation over all components of a type, or indirectly through the Entity interface which is just a thin wrapper over ComponentStore with an entity id property.

Component state changes are done via ComponentUpdateSystem which stores update lists for future frames, and only applies changes to ComponentStore when the state has been confirmed. The ComponentUpdateSystem stores a list of what frame each component was confirmed on. This list can allow system to know if they need to update their local state (such as a change in position would cause the rendering system to update its model matrix).