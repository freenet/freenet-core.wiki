# Application

Software built on Locutus and distributed through Locutus. In the model-view-controller (MVC) architectural pattern, an application is the **View**. An application may include multiple [components](#component) and [contracts](#contract).

# Component

A reusable software library that can be used by multiple [applications](#Application).

# Contract

A contract is WebAssembly code with associated data known as the [Contract State](#contract-state). The role of the contract is to determine:

* Is the state *valid* for this contract?
* Under what circumstances can the state be modified or updated? (see [Delta](#delta))
* How can two valid states be merged to produce a third valid state?

In the model-view-controller (MVC) architectural pattern, a contract is the **Controller**.

# Contract State

This is data associated with a contract which can be retrieved by [Applications](#application) and [Components](#component).

In the MVC architectural pattern, the contract state is the **Model**.

# Delta

