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