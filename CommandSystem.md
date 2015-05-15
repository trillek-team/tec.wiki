## Overview
Commands are used to control flow of systems. Each command is a function infect that gets passed a pointer to the calling system. Commands are processed at the beginning of each system's update method and therefore are free to modify the system's  state. 

## Usage
`auto function = [](CommandSystem* caller) {};
 CommandSystem::QueueCommand(std::move(function));`.