# C4 Architecture – WolfSSL Embedded TLS

## 1. Context Diagram (Level 0)

```mermaid
flowchart LR
    %% external actors
    actor "Firmware Developer" as FD
    actor "Embedded Device" as Dev
    actor "Host PC / Debugger" as Host
    actor "Cloud Backend (OTA)" as Cloud

    %% system under design
    system "WolfSSL TLS Library" as W

    %% relationships
    FD --> W : selects build options, supplies config
    Dev --> W : uses library to protect traffic
    Host --> W : performs static analysis, runs unit tests
    Cloud --> W : OTA images, certificate revocation
```

*Description:* The WolfSSL library sits between the application code on an embedded device and the transport layer (Wi‑Fi, BLE, UART). The developer chooses compile‑time options, the host tools exercise the library, and the cloud may deliver updates or revoke certificates.

## 2. Container / Component Diagram (Level 1 & 2)

```mermaid
flowchart TB
    %% boundary of the embedded target
    subgraph "WolfSSL Library"
        direction TB

        module "wolfcrypt" as WC
        module "ssl/tls Engine" as ST
        module "I/O Abstraction" as IO
    end

    %% connections to external world
    actor "Application Code" as App
    actor "Network Stack / Driver" as Net
    actor "Cryptographic Hardware" as HW

    App --> WC : API calls (hash, cipher, RSA/ECC)
    WC --> ST : primitive results
    ST --> IO : send/receive records
    IO --> Net : underlying read/write callbacks
    Net --> HW : optional hardware acceleration

    %% intra‑library flows
    WC -->|key derivation| ST
    ST -->|certificate verification| WC
    ST -->|handshake messages| IO
```

*Description:* The library is split into three logical containers:

- **wolfcrypt** – pure crypto primitives (hashes, symmetric ciphers, RSA/ECC/DSA operations, PKI structures, fast math). It is purely compute‑oriented and does not know about TLS records.
- **ssl/tls Engine** – implements the TLS/DTLS protocol state machine, record layer, certificate verification, key exchange, and session resumption. It consumes wolfcrypt results and triggers I/O to transmit records.
- **I/O Abstraction** – a thin wrapper that the application fills with device‑specific read/write callbacks (`WOLFSSL_IA_READ_FUNC`, `WOLFSSL_IA_WRITE_FUNC`). It isolates the protocol code from the actual hardware (UART, SPI, Wi‑Fi driver, TCP socket, etc.).

Arrows illustrate the data flow: applications call wolfcrypt directly for non‑TLS crypto; the SSL engine wolfSSL uses those primitives; both ultimately go through the I/O callbacks to talk to the network.

*All node labels are enclosed in double quotes to avoid the “Syntax error in text” rendering issue on GitHub.*