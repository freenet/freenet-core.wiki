# Glossary

## Application

Software built on Locutus and distributed through Locutus.

Applications run in the browser and can be built with tools like React, TypeScript, and Vue.js. An application may use multiple [[components](https://github.com/freenet/locutus/wiki/Glossary/_edit#component)](#component) and [[contracts](https://github.com/freenet/locutus/wiki/Glossary/_edit#contract)](#contract).

Applications are compressed and distributed via a [[container contract](https://github.com/freenet/locutus/wiki/Glossary/_edit#container-contract)](#container-contract).

## Application Component

Similar to an [[application](https://github.com/freenet/locutus/wiki/Glossary/_edit#application)](#application) except designed to be a reusable library, so may not include an `index.html`.

Like applications, components are made available through the [[web proxy](https://github.com/freenet/locutus/wiki/Glossary/_edit#web-proxy)](#web-proxy), similar to how JavaScript libraries are distributed over a [[CDN](https://cdnjs.com/)](https://cdnjs.com/). They can be imported by an application using the HTML `<script>` tag.

## Container Contract

A contract that contains an [[application](https://github.com/freenet/locutus/wiki/Glossary/_edit#application)](#application) or [[component](https://github.com/freenet/locutus/wiki/Glossary/_edit#component)](#component) as state, accessed through the [[web proxy](https://github.com/freenet/locutus/wiki/Glossary/_edit#web-proxy)](#web-proxy).

For example, if the [[contract id](https://github.com/freenet/locutus/wiki/Glossary/_edit#contract-id)](#contract-id) is `ABCD1234EFGH5678` then visiting `http://localhost:PORT/ABCD1234EFGH5678` will cause the application/component to be retrieved from Locutus, decompressed, and sent to the browser where it can execute.

## Contract

A contract is [[WebAssembly code](https://github.com/freenet/locutus/wiki/Glossary/_edit#contract-code)](#contract-code) with associated data like the [[contract state](https://github.com/freenet/locutus/wiki/Glossary/_edit#contract-state)](#contract-state). The role of the contract is to determine:

- Is the state *valid* for this contract?
- Under what circumstances can the state be modified or updated? (see [[Delta](https://github.com/freenet/locutus/wiki/Glossary/_edit#delta)](#delta))
- How can two valid states be merged to produce a third valid state?

## Contract Code

## Contract Code Id

## Contract Instance

[[Contract code](https://github.com/freenet/locutus/wiki/Glossary/_edit#contract-code)](#contract-code) together with a specific set of [[parameters](https://github.com/freenet/locutus/wiki/Glossary/_edit#contract-parameters)](#contract-parameters). The relationship between a contract instance and its contract code is analagous to that between a [[class](https://en.wikipedia.org/wiki/Class_(computer_programming))](https://en.wikipedia.org/wiki/Class_(computer_programming)) and an [[object](https://en.wikipedia.org/wiki/Object_(computer_science))](https://en.wikipedia.org/wiki/Object_(computer_science)) that's an instance of that class in object-oriented programming.

### Contract Instance ID

A unique identifier for a contract and a specific set of parameters generated from their hash as follows:

```rust
let contract_code_id = hash(contract_code);
let contract_instance_id = hash(contract_code_id + contract_parameters);
```

## Contract Parameters

A **contract's parameters** is data that forms part of a contract; the contract's [[location](https://github.com/freenet/locutus/wiki/Glossary/_edit#location)](#location) is determined by the code of the contract together with its parameters. Using object-oriented terminology, you could view a contract as a *class*, and a contract+parameters as an *instance* of that class.

## Contract State

A **contract's state** is data associated with a contract that can be retrieved by [[Applications](https://github.com/freenet/locutus/wiki/Glossary/_edit#application)](#application) and [[Components](https://github.com/freenet/locutus/wiki/Glossary/_edit#component)](#component). The role of a contract is to control how its state can be modified and efficiently propagated through the network.

## Location

Both [[contracts](https://github.com/freenet/locutus/wiki/Glossary/_edit#contract)](#contract) and [[peers](https://github.com/freenet/locutus/wiki/Glossary/_edit#peer)](#peer) have locations; this is a floating point number between 0 and 1, which lie on a ring so `0.0` and `1.0` are actually the same location. Distance between locations is measured as the shortest distance around the ring. So, for example, the distance between `0.1` and `0.9` is `0.2`.

A contract's location is computed from `hash(hash(contract_code) + contract_parameters)`. A peer's location is determined when it joins the network in a way that makes it difficult for peers to choose their own locations (to mitigate against [[Sybil attacks](https://en.wikipedia.org/wiki/Sybil_attack)](https://en.wikipedia.org/wiki/Sybil_attack)).

## Peer

A peer is a computer running Locutus that participates in the peer-to-peer network. Anyone can run a Locutus peer, and any user of Locutus is also a peer.

## State Delta

Represents a modification to some state - similar to a [[diff](https://en.wikipedia.org/wiki/Diff)](https://en.wikipedia.org/wiki/Diff) in source code. The exact format of a delta is determined by the contract. A contract will determine whether a delta is valid - perhaps by verifying it is signed by someone authorized to modify the contract state. A delta may be created in response to a [[State Summary](https://github.com/freenet/locutus/wiki/Glossary/_edit#state-summary)](#state-summary) as part of the [[State Synchronization](https://github.com/freenet/locutus/wiki/Glossary/_edit#state-synchronization)](#state-synchronization) mechanism.

## State Summary

Given a contract state, this is a small piece of data that can be used to determine a [[delta](https://github.com/freenet/locutus/wiki/Glossary/_edit#delta)](#delta) between two contracts as part of the [[state synchronization](https://github.com/freenet/locutus/wiki/Glossary/_edit#state-synchronization)](#state-synchronization) mechanism. The format of a state summary is determined by the state's contract.

## State Synchronization

Given two valid states for a contract, the state synchronization mechanism allows the states to be efficiently *merged* over the network to ensure [[eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency)](https://en.wikipedia.org/wiki/Eventual_consistency).

## Web Proxy