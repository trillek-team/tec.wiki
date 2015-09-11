**stub**
 
## Usage
* Implement EventQueue<_Event_> class
* Write your On(std::shared_ptr<_Event_> data) method to act when a incoming event happens
* On the main loop, at some point would be necesary to call EventQueue<_Event_>::ProcessEventQueue() to check 