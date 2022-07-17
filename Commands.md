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
* allyCreepRequest
    * Creates an allyCreepRequest for a specified room, that can optionally be assigned to a specified commune
    * If a room is in range it will respond to the request by sending allyVanguards, who will build ally construction sites until there are none left