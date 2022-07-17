## Introduction

`commands.ts` contains a set of global functions that can be called from the console, completing tasks quickly.

## Usage

Because the functions are properties of global, they can be called without qualifiers in console. Here is an example using clearMemory
```TS
clearMemory()
> Return message
```

## Functions

* clearMemory
    * removes all properties from Memory
* killAllCreeps
    * kills every owned creep, or those with specified roles
* removeAllCSites
    * removes all owned construction site, or those with specified types
* destroyAllStructures
    * destroys all structures in a given owned room, or those with specified types
* destroyCommuneStructures
    * destroys all structures in every commune, or those of specified types
* claim
    * Designates a specified commune to respond to a claimRequest for a specified room. Or if there is not yet a claimRequest, it creates one
* allyCreepRequest("room_name")
    * Help someone near you out. Sends a vanguard pioneer to help build someone's base up. That someone must be on your allyList.