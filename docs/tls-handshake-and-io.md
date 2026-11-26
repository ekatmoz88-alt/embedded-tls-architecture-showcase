# TLS Handshake & I/O Abstraction – WolfSSL

## 1. Custom I/O Callbacks (Network Abstraction)

WolfSSL separates the **protocol logic** from the **transport I/O** by providing a set of function pointers that the application must supply at initialization time:

| Callback | Prototype | Purpose |
|----------|-----------|---------|
| `ia_read` | `int (*ia_read)(void *ctx, unsigned char *buf, int sz)` | Reads up to `sz` bytes from the device into `buf`. Returns the number of bytes read (or a negative error code). |
| `ia_write` | `int (*ia_write)(void *ctx, const unsigned char *buf, int sz)` | Writes `sz` bytes from `buf` to the network medium. Returns the number of bytes written (or a negative error code). |
| `ia_timer` | `void (*ia_timer)(void *ctx, int milliseconds)` (optional) | Implement a simple busy‑wait or hardware timer for timeout handling during handshake. |
| `ia_random` | `void (*ia_random)(unsigned char *out, int sz)` (optional) | Provide random bytes for non‑deterministic parts of the handshake. |

The `ctx` parameter is a user‑supplied opaque context (often a structure containing a UART handle, SPI handle, or socket fd). The library never assumes a POSIX socket; it simply calls these callbacks, making it possible to run WolfSSL on MCUs, RTOS‑based devices, or even in a bare‑metal loop.

**Typical setup (Zephyr example):**

```c
static struct {
    uart_dev_t *uart;
} wolf_io_ctx;

static int wolf_read(void *ctx, unsigned char *buf, int sz)
{
    /* read from UART driver */
    return uart_read(ctx->uart, buf, sz);
}

static int wolf_write(void *ctx, const unsigned char *buf, int sz)
{
    /* write to UART driver */
    return uart_write(ctx->uart, buf, sz);
}

/* Register callbacks */
wolfssl_set_ia_read_fn(wolf_read);
wolfssl_set_ia_write_fn(wolf_write);
wolfssl_set_ia_ctx(&wolf_io_ctx);
```

## 2. Certificate and Key Management

- **X.509 certificates** are stored in DER or PEM format. WolfSSL can load them via `wc_LoadCertPEM()` or `wc_LoadCertDER()`.
- **Private keys** may be RSA or ECC. The library supports `wc_RSA_PrivateKeyDecode` / `wc_EccPrivateKeyDecode`.
- **Key storage options:**
  - **Flash/EEPROM** – generate once, store permanently.
  - **Secure element** – off‑load key material to a hardware TEE/SE.
  - **Runtime generation** – generate a temporary key pair for testing, then discard.
- **Verification** – the TLS engine checks the peer’s certificate chain against trusted CA roots supplied via `wc_SetClientCaFile` / `wc_SetServerCaFile`. If a certificate fails verification, the handshake aborts and an error code (e.g., `WS_ERROR_VERIFY_CERT`) is returned to the application.

## 3. Sequence Diagrams (Mermaid)

### 3.1 TLS 1.3 Handshake (Client → Server)

```mermaid
sequenceDiagram
    participant Client as C
    participant Server as S
    participant wolfcrypt as WC
    participant ssl_engine as ST
    participant IO as IO
    participant Network as Net

    C->>ST: ClientHello (random, key_share)
    ST->>WC: compute DH/ECC share, generate signatures
    WC-->>ST: raw crypto material
    ST->>IO: write ClientHello over network
    IO->>Net: transport write (TCP/UDP/BLE)
    Net-->>S: deliver ClientHello

    S->>WC: verify client key share, generate server key share
    WC-->>ST: crypto results
    ST->>IO: write ServerKeyExchange, ServerHelloDone
    IO->>Net: transport write
    Net-->>C: deliver ServerHello

    C->>ST: verify server cert & key, finish
    ST->>WC: verify signatures
    WC-->>ST: verification status
    ST->>IO: write Finish, ChangeCipherSpec
    IO->>Net: transport write
    Net-->>C: deliver Finish

    Note over C, S: TLS 1.3 encrypted flight established.
```

*Key points:*
- The **wolfcrypt** module performs all modular exponentiations and signature calculations.
- The **ssl_engine** drives the state machine, calls wolfcrypt, and invokes the **I/O callbacks** to ship messages.
- After the final `Finish` message, both sides transition to the encrypted data phase.

--- 

### 3.2 Certificate Verification Failure (Client → Server)

```mermaid
sequenceDiagram
    participant Client as C
    participant Server as S
    participant wolfcrypt as WC
    participant ssl_engine as ST
    participant IO as IO
    participant Net as Net
    participant TrustStore as TS

    C->>ST: ClientHello (includes certificate request)
    ST->>WC: verify peer certificate chain
    WC->>TS: lookup trusted CA, compare signatures
    TS-->>WC: certificate valid / error code
    WC-->>ST: verification status (OK or WS_ERROR_VERIFY_CERT)
    alt verification OK
        ST->>IO: write ChangeCipherSpec & Finish
        IO->>Net: transport write
    else error
        ST->>C: return error WS_ERROR_VERIFY_CERT
        C->>ST: abort handshake
        Note over C: "Certificate verification failed – possible replay or MITM"
    end
```

*Key points:*
- The **trust store** (`TS`) may be a local CA bundle flashed into the device.
- If the peer’s certificate cannot be validated, the library immediately returns an error **without** proceeding to the encrypted phase.
- The application can decide to retry, fall back to a different certificate, or log the event for forensic analysis.

--- 
*All Mermaid diagrams use double‑quoted labels (e.g., `"Client"`) to prevent the “Syntax error in text” rendering problem on GitHub.*