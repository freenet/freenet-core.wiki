# Transport Layer

Locutus relies on [rust-libp2p](https://github.com/libp2p/rust-libp2p) to handle communication between peers. It is responsible for the reliable transmission of small and large messages, along with encryption of these messages to prevent monitoring and malicious modification.

See:
* [Issue #2 - NAT traversal](https://github.com/freenet/locutus/issues/2)