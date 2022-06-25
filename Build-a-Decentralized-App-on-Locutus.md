# What is Locutus? 

Locutus is a global decentralized key-value store, in which keys are cryptographic contracts which specific what values are permissible, and the conditions under which those values can be updated. Values are also known as a contract's "state".

Locutus is a peer-to-peer network, data is stored on a distributed fashion across peers participating in the network, there are no servers.

Applications on Locutus can be built in any language supported by web browsers, including JavaScript and WebAssembly, and tools like React. 

These applications are distributed on Locutus, and can get, put, and update contracts through a websocket connection to the local Locutus peer.

# Writing a Contract

We use webassembly for contracts, which means contracts can be implemented in
any language that compiles to webassembly. Contracts consist of the webassembly
code, and it's "parameters", which is arbitrary data packaged with the contract.