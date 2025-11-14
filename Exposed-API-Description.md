### **Oracipher Core: Public API Reference**

This document provides a detailed description of all publicly exposed functions in `hsc_kernel.h`.

---

#### 1. Initialization & Global Management

These functions manage the library's lifecycle and must be used to ensure the correct setup and teardown of all cryptographic subsystems.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_init()` | **(Must be called first)** Initializes the entire core library. This critical step performs all necessary low-level setup, including: initializing `libsodium` (ensuring it's thread-safe and selects optimal algorithms), `libcurl` (for network requests), `OpenSSL` (for PKI operations), and **loading the mandatory global security pepper** from the environment. |
| `void hsc_cleanup()` | **(Must be called last)** Securely cleans up all global resources created by `hsc_init()`, including **wiping the security pepper from memory**. It must be called before the program exits to ensure a clean shutdown. |
| `void hsc_random_bytes(void* buf, size_t size)` | Fills a buffer with cryptographically secure random bytes using `libsodium`'s CSPRNG. This is the only approved method for generating keys, nonces, salts, or any other random material required for cryptographic operations. |
| `void hsc_set_log_callback(hsc_log_callback callback)` | Registers a user-defined callback function to receive all internal log messages from the library. This allows the client application to control how logs are processed and displayed. |

---

#### 2. Master Key Pair Management

These APIs handle the core, long-term identity key pairs based on the Ed25519 signature algorithm.

| Function Signature | Purpose |
| :--- | :--- |
| `hsc_master_key_pair* hsc_generate_master_key_pair()` | Generates a new Ed25519 master key pair. The private key is automatically allocated in **secure memory (via `sodium_malloc`)** to prevent it from being swapped to disk. Returns an opaque handle that must be freed using `hsc_free_master_key_pair`. |
| `hsc_master_key_pair* hsc_load_master_key_pair_from_private_key(const char* priv_key_path)` | Loads a raw private key from a file into **secure memory** and derives the corresponding public key to create the key pair handle. |
| `int hsc_save_master_key_pair(...)` | Saves the public and private key components of a key pair to separate files. |
| `void hsc_free_master_key_pair(hsc_master_key_pair** kp)` | **(Mandatory)** Securely frees a master key pair handle. It **first securely overwrites the memory region holding the private key** before freeing the structure itself, preventing sensitive data from lingering in memory. |
| `int hsc_get_master_public_key(...)` | Extracts the raw public key bytes from an `hsc_master_key_pair` handle. |

---

#### 3. PKI & Certificate Management

This set of APIs handles all operations related to Public Key Infrastructure (PKI) and is central to establishing identity and trust.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_generate_csr(...)` | Generates a PEM-formatted Certificate Signing Request (CSR) from a master key pair and a username. This CSR must be submitted to a Certificate Authority (CA) to obtain a signed X.509 certificate. |
| `void hsc_free_pem_string(char* pem_string)` | Frees the memory allocated for the PEM string by `hsc_generate_csr`. |
| `int hsc_verify_user_certificate(...)` | **(Core Security Function)** Performs a complete and strict validation of a user certificate. This function sequentially checks:<br>1. **Signature Chain**: Verifies the certificate was signed by the provided trusted CA.<br>2. **Validity Period**: Ensures the certificate is not expired or not yet valid.<br>3. **Subject Match**: Confirms the certificate's Common Name (CN) matches the expected identity.<br>4. **Revocation Status**: Performs a mandatory OCSP check to ensure the certificate has not been revoked. Any failure to confirm a "Good" status (including network errors) results in validation failure, enforcing a strict **fail-closed** policy. |
| `int hsc_extract_public_key_from_cert(...)` | Extracts the raw 32-byte Ed25519 public key from a certificate **after it has been successfully verified**. This is the standard method for obtaining a trusted public key for a communication partner. |

---

#### 4. Key Encapsulation (Asymmetric Cryptography)

This set of APIs implements the Key Encapsulation Mechanism (KEM) using X25519 for securely exchanging session keys.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_encapsulate_session_key(...)` | **(Asymmetric Encryption)** Encapsulates (wraps) a session key using the recipient's public key and the sender's private key. Only the intended recipient can decrypt the result. |
| `int hsc_decapsulate_session_key(...)` | **(Asymmetric Decryption)** Decapsulates a session key. The recipient uses the sender's public key and their own private key to decrypt the encapsulated data and recover the original session key. |

---

#### 5. High-Level Hybrid Encryption (File I/O)

These are convenience functions that perform the entire hybrid encryption/decryption workflow on files.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_hybrid_encrypt_stream_raw(...)` | A high-level function that performs a complete hybrid encryption of an input file to an output file. It automatically handles session key generation, key encapsulation (for the recipient's raw public key), and streaming symmetric encryption of the file content. |
| `int hsc_hybrid_decrypt_stream_raw(...)` | The corresponding high-level decryption function. It reads the encrypted file, decapsulates the session key, and decrypts the file content in a streaming fashion, writing the result to the output file. |

---

#### 6. One-Shot AEAD Symmetric Encryption

Suitable for encrypting smaller, single blocks of data where streaming is not required. It uses the XChaCha20-Poly1305 AEAD construction.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_aead_encrypt(...)` | Provides authenticated encryption. It encrypts a message with a symmetric key and generates an authentication tag, bundling them together. This ensures both confidentiality and integrity. |
| `int hsc_aead_decrypt(...)` | Decrypts and verifies data from `hsc_aead_encrypt`. It will fail if the ciphertext or authentication tag has been tampered with in any way. |

---

#### 7. Streaming Symmetric Encryption

This powerful API is designed for large files or data streams, allowing data to be processed in chunks with a minimal memory footprint. It uses the XChaCha20-Poly1305 secret stream construction.

| Function Signature | Purpose |
| :--- | :--- |
| `hsc_crypto_stream_state* hsc_crypto_stream_state_new_push(...)` | Creates and initializes an **encryption stream**. It generates a stream header, which must be sent to the recipient as it is required for decryption. |
| `hsc_crypto_stream_state* hsc_crypto_stream_state_new_pull(...)` | Creates and initializes a **decryption stream** using the stream header received from the sender. |
| `void hsc_crypto_stream_state_free(...)` | Securely wipes and frees the memory associated with a stream state object. |
| `int hsc_crypto_stream_push(...)` | Encrypts one chunk of data in the stream. This is called in a loop to process a large file. The final chunk must be marked with the `HSC_STREAM_TAG_FINAL` tag. |
| `int hsc_crypto_stream_pull(...)` | Decrypts one chunk of data from the stream. It also verifies the integrity of each chunk; the operation will fail if any chunk has been modified. |

---

#### 8. Secure Memory Management

These functions expose `libsodium`'s secure memory utilities, allowing client applications to handle sensitive data safely.

| Function Signature | Purpose |
| :--- | :--- |
| `void* hsc_secure_alloc(size_t size)` | Allocates a block of protected memory (using `sodium_malloc`) that is locked and cannot be swapped to disk. **Strongly recommended** for storing any sensitive plaintext, such as session keys or decrypted data. |
| `void hsc_secure_free(void* ptr)` | Securely frees memory allocated by `hsc_secure_alloc`. Before freeing, it **reliably overwrites the memory with zeros** (using `sodium_free`). |

---

#### 9. Expert-Level APIs

**Warning:** These functions are designed for advanced users who have a deep understanding of cryptography. Improper use can lead to severe security vulnerabilities.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_derive_key_from_password(...)` | Derives a key from a password using the library's configured Argon2id parameters and internal security pepper. |
| `int hsc_convert_ed25519_pk_to_x25519_pk(...)` | Converts an Ed25519 public key (for signing) into an X25519 public key (for key exchange). |
| `int hsc_convert_ed25519_sk_to_x25519_sk(...)` | Converts an Ed25519 secret key into an X25519 secret key. **The output is highly sensitive.** |
| `int hsc_aead_encrypt_detached(...)` | A low-level AEAD encryption variant that returns the ciphertext and authentication tag in separate buffers. **FATAL WARNING: Never reuse a nonce with the same key.** |
| `int hsc_aead_decrypt_detached(...)` | The corresponding low-level AEAD decryption function that accepts a detached authentication tag. |
