# Application

Software built on Locutus and distributed through Locutus. In the [model-view-controller](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) (MVC) architectural pattern, an application is the **View**. An application may include multiple [components](#component) and [contracts](#contract). Applications run in the browser and can be built with tools like React, TypeScript, Vue.js, etc.

# Component

A reusable software library that can be used by multiple [applications](#Application).

# Contract

A contract is WebAssembly code with associated data known as the [Contract State](#contract-state). The role of the contract is to determine:

* Is the state *valid* for this contract?
* Under what circumstances can the state be modified or updated? (see [Delta](#delta))
* How can two valid states be merged to produce a third valid state?

In the MVC architectural pattern, a contract is the **Controller**.

# Contract State

This is data associated with a contract which can be retrieved by [Applications](#application) and [Components](#component).

The contract state corresponds to the **Model** in the MVC architectural pattern.

# Delta

