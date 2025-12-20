Distributed Collaborative Document System (Docs++)
Overview

Docs++ is a multi-tier distributed document system implemented in C, designed to replicate the core collaborative features of Google Docs from scratch. The system enables multiple concurrent clients to interact with documents through a central coordinator while ensuring data consistency and system durability.

System Architecture

The system consists of three fundamental components communicating via TCP sockets:

Naming Server (NM): Acts as the central hub, maintaining file-to-storage mappings and handling coordination between clients and storage nodes.

Storage Servers (SS): Responsible for physical data persistence, sentence-level synchronization, and file retrieval.

User Clients: Provide the interface for performing document operations such as creation, editing, and real-time streaming.

Core Features

Sentence-Level Concurrency: Implements a fine-grained locking mechanism where individual sentences are locked during edits, allowing multiple users to work on different parts of the same file simultaneously.

Real-Time Streaming: Facilitates word-by-word content delivery directly from Storage Servers to Clients with a simulated 0.1-second delay for a dynamic user experience.

Optimized Metadata Retrieval: Utilizes Tries, Hashmaps, and an LRU cache on the Naming Server to quickly locate files and metadata, targeting sub-linear O(N) search performance.

Fault Tolerance: Features asynchronous replication where files are duplicated across storage nodes, supported by a heartbeat monitor to detect and handle server failures.

Remote Command Execution: Allows users to execute file contents as shell commands on the Naming Server, with output piped directly back to the client.

Bonus Functionality

    Hierarchical Structures: Implemented folder and subfolder organization using a flattening technique for efficient storage.

    Versioned Checkpoints: Supports saving and reverting document states using a version-based file system.

    Access Management: Maintains a dedicated list to track and manage user requests for file permissions.

Unique Factors

    Load Balancing: Implements Round-Robin selection for Storage Servers to ensure even distribution of client requests and prevent server overwhelm.

    Metadata Persistence: Ensures Naming Server resilience through a nm_metadata.dat backup file and custom signal handling for graceful shutdowns.

    Robust Writes: Features a strict writing implementation involving sentence validation and sentence-level locking to maintain integrity.

Technical Specifications & Assumptions

    Storage Limit: The system is configured to support a maximum of 10 Storage Servers simultaneously.

    Cache Capacity: The LRU cache is limited to 128 entries to balance memory usage and performance.

    Buffer Management: File operations utilize a 4096-byte buffer for efficient chunk-based data processing.

    Networking: The system assumes a connection backlog of 10 for handling simultaneous TCP handshakes.

Getting Started
Compilation

The project requires the POSIX thread and real-time libraries. Use the following flags:
gcc -pthread -lrt [other_files] -o Docs++


Execution

    Start the Naming Server on your central device.

    Start Storage Servers: ./ss_executable <naming_server_ip> <storage_server_ip> <storage_server_port>

    Start Clients: ./client_executable <naming_server_ip>