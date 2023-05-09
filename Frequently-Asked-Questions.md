# What is Freenet?

Freenet is a non-profit organization founded in 2001. It aims to develop and spread technological solutions that promote open and democratic information distribution over the Internet and future electronic communication networks. It ensures the free and unrestricted exchange of all forms of intellectual, scientific, literary, social, artistic, creative, human rights, and cultural expressions, without any interference from state, private, or special interests.

# What is Freenet's history?

Freenet originated from a student project by Ian Clarke at the University of Edinburgh in 1999. The software Clarke created, known as "Fred," was designed as a decentralized information storage and retrieval system. The system provides internet anonymity by storing encrypted content snippets on user computers and connecting through intermediate computers, which pass on content requests without knowing the full file contents. This design allows users to publish or retrieve information anonymously.

In 2019, Ian Clarke began work on a sequel to Fred, called "Locutus." This new project represents a ground-up redesign that takes into account the very different internet environment that exists today, along with many lessons learned from the development and operation of Fred. In 2023 Clarke announced that Fred would be spun-out into a separate project run by its maintainers, leaving Clarke and the non-profit organization to focus on Locutus, which would be subsequently known as "Freenet 2023" or just "Freenet."

# How is Locutus distinct from Freenet?

Locutus and Freenet, while both being products of Ian Clarke's vision, have several key differences:

* Programming Language: Unlike Freenet, which was developed in Java, Locutus is implemented in Rust. This shift in programming language brings about performance improvements and increased safety due to Rust's memory management features.

* Anonymity: Freenet was designed with a strong focus on anonymity, providing it by default. In contrast, Locutus does not offer built-in anonymity. However, it is designed in such a way that anonymizing systems can be layered on top of it if desired.

* Functionality: While Freenet (Fred) can be likened to a decentralized hard disk, Locutus not only stores data but also performs computations, making it akin to a fully decentralized computer.

* Real-time Interaction: Locutus introduces a subscription model for data. Users can subscribe to specific data and receive immediate notifications when changes occur. This feature enables the development of real-time interactive systems, such as messaging and social networking platforms, which were not inherently supported in Freenet.
