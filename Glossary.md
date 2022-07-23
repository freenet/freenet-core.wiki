# Application

Software built on Locutus and distributed through Locutus. In the [model-view-controller](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) (MVC) architectural pattern, an application is the **View**. An application may include multiple [components](#component) and [contracts](#contract). Applications run in the browser and can be built with tools like React, TypeScript, Vue.js, etc.

# Component

A reusable software library that can be used by multiple [applications](#Application). Like an application, a component may use multiple contracts. 

# Contract

A contract is WebAssembly code with associated data known as the [Contract State](#contract-state). The role of the contract is to determine:

* Is the state *valid* for this contract?
* Under what circumstances can the state be modified or updated? (see [Delta](#delta))
* How can two valid states be merged to produce a third valid state?

In the MVC architectural pattern, a contract is the **Controller**.

# Contract State

This is data associated with a contract that can be retrieved by [Applications](#application) and [Components](#component).

The contract state corresponds to the **Model** in the MVC architectural pattern.

# Contract Parameters

This is data that forms part of a contract; the contract's [location](#location) is determined by the code of the contract together with its parameters. Using object-oriented terminology, you could view a contract as a *class*, and a contract+parameters as an *instance* of that class.

# Delta

A delta represents a modification to some state - similar to a [diff](https://en.wikipedia.org/wiki/Diff) in source code. The exact format of a delta is determined by a contract. A contract will determine whether a delta is valid - perhaps by verifying it is signed by someone authorized to modify the contract state. A delta may be created in response to a [State Summary](#state-summary) as part of the [State Synchronization](#state-synchronization) mechanism.

# Location

Both [contracts](#contract) and [peers](#peer) have locations; this is a floating point number between 0 and 1, which lie on a ring so `0.0` and `1.0` are actually the same location. Distance between locations is measured as the shortest distance around the ring. So, for example, the distance between `0.1` and `0.9` is `0.2`.

A contract's location is computed from `hash(hash(contract_code) + contract_parameters)`. A peer's location is determined when it joins the network in a way that makes it difficult for peers to choose their own locations (to mitigate against [Sybil attacks](https://en.wikipedia.org/wiki/Sybil_attack)).

# Peer

A peer is a computer running Locutus that participates in the peer-to-peer network. Anyone can run a Locutus peer, and any user of Locutus is also a peer.

# State

See [Contract State](#contract-state)

# State Summary

Given a contract state, this is a small piece of data that can be used to determine a [delta](#delta) between two contracts as part of the [state synchronization](#state-synchronization) mechanism. The format of a state summary is determined by the state's contract.

# State Synchronization

Given two valid states for a contract, the state synchronization mechanism allows the states to be efficiently *merged* over the network to ensure [eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency).