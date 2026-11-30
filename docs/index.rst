Reborn Protocol Reference Documentation
========================================

This reference documentation describes the Reborn protocol. It gives
developers detailed packet structure specifications, encoding formats, and
implementation guidelines for Reborn servers and clients.

.. note::

   If the protocol is new to you, start with :doc:`protocol/overview`. This
   document explains why everything adds 32 and why the protocol has three
   string types. It also explains other architectural decisions from the late
   1990s.

.. toctree::
   :maxdepth: 2
   :caption: Protocol Specification:

   protocol/overview
   protocol/data-types
   protocol/strings
   protocol/encryption
   protocol/versions-encryption
   protocol/early-generations
   protocol/listserver-client
   protocol/packet-structures
   protocol/client-id-coverage
   protocol/version-gated-behavior
   protocol/npc-properties
   protocol/rc-nc-protocols
   protocol/gmap
   protocol/gserver-behavior
   protocol/level-link-implementation
   protocol/level-file-formats
   protocol/serverside-behavior
   protocol/udp-peer-channel
   protocol/3d-client-torque-connection
   protocol/3d-client-session
   protocol/3d-client-scripts
   protocol/3d-implementation-notes

.. toctree::
   :maxdepth: 2
   :caption: Implementation:

   implementation/pyreborn-analysis
   implementation/pyreborn-gaps
   implementation/conformance
   implementation/gs1-language
   implementation/gs1-client-host
   implementation/tile-type-tables
   implementation/gs2-engine
   implementation/gs2-name-surface
   implementation/gs2-gui-core-controls
   implementation/gs2-gui-layout-controls
   implementation/gs2-gui-remaining-controls
   examples/usage

About This Documentation
========================

The authors analyzed the GServer-v2 codebase to produce this documentation.
The documentation contains:

* Complete packet structure specifications (100+ packets documented)
* Primitive-level encoding details for cross-language implementation
* The infamous G-type encoding explained with visual diagrams
* The three string types (yes, three) and their gotchas
* ENCRYPT_GEN_5 and ENCRYPT_GEN_2 protocol implementations with flow diagrams
* Full player-property AND NPC-property tables (separate enums, props 0-83)
* The RC and NC admin sub-protocols, including the NC GEN_2 login handshake
* The GMAP coordinate system and the local-vs-world coordinate quirk
* PyReborn library conformance analysis
* GS2 bytecode container, VM semantics, and client host reference
* Implementation examples in Python, JavaScript, and C++

The OpenReborn2 project maintains this documentation. Developers can use it
to make compatible Reborn clients and servers in any programming language.

Reading Order
=============

For newcomers to the Reborn protocol:

1. :doc:`protocol/overview` - The big picture and common pitfalls
2. :doc:`protocol/data-types` - G-type encoding (the +32 obsession)
3. :doc:`protocol/strings` - The three string types and the PLO_LEVELLINK trap
4. :doc:`protocol/encryption` - Packet bundling, compression, and "encryption"
5. :doc:`protocol/versions-encryption` - The client version table and which PLTYPE picks which encryption gen
6. :doc:`protocol/packet-structures` - Individual packet formats

For existing developers:

* :doc:`protocol/gserver-behavior` - How GServer-v2 actually implements things
* :doc:`protocol/version-gated-behavior` - Everything the server does differently per client version
* :doc:`protocol/npc-properties` - The NPC property enum (distinct from player props)
* :doc:`protocol/rc-nc-protocols` - RC/NC admin sub-protocols and the GEN_2 login
* :doc:`protocol/gmap` - GMAP coordinate frames and the local/world quirk
* :doc:`implementation/pyreborn-analysis` - Conformance issues and fixes
* :doc:`implementation/gs1-language` - GS1 language dialect and recovery policy
* :doc:`implementation/gs1-client-host` - Client-side GS1 host behavior and verification
* :doc:`implementation/tile-type-tables` - Classic and new-world tile-type selection
* :doc:`implementation/gs2-engine` - GS2 bytecode, runtime semantics, and host policy

Contributing
============

The OpenReborn2 project makes this documentation open source and welcomes
contributions. The project source is available on GitHub.

Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
