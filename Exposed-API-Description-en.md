#### 1. Initialization & Global Management

These functions manage the library's lifecycle and must be called correctly at the beginning and end of your program.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_init()` | **(Must be called first)** Initializes the entire core library. It performs all necessary low-level initialization, including initializing `libsodium` (ensuring optimal algorithms are selected and that it's thread-safe), `libcurl` globally (for OCSP network requests), and `OpenSSL`. |
| `void hsc_cleanup()` | **(Must be called last)** Cleans up the global resources created by `hsc_init()`. It should be called before the program exits to ensure all handles are released cleanly. |
| `void hsc_random_bytes(void* buf, size_t size)` | Generates cryptographically secure random bytes. Internally, it calls `libsodium`'s `randombytes_buf`, which is significantly more secure than the standard C library's `rand()`. It's suitable for generating keys, salts, nonces, etc. |

---

#### 2. Master Key Pair Management

These APIs are used to handle the core, long-term identity key pairs (Ed25519).

| Function Signature | Purpose |
| :--- | :--- |
| `hsc_master_key_pair* hsc_generate_master_key_pair()` | Generates a brand new master key pair (public + private key). The private key is automatically allocated in **protected secure memory** to prevent it from being swapped to disk. It returns an opaque pointer that must be freed using `hsc_free_master_key_pair`. |
| `hsc_master_key_pair* hsc_load_master_key_pair_from_private_key(const char* priv_key_path)` | Loads a private key from a file, derives the corresponding public key, and assembles them into a key pair structure. The loaded private key is also stored in **secure memory**. |
| `int hsc_save_master_key_pair(const hsc_master_key_pair* kp, const char* pub_key_path, const char* priv_key_path)` | Saves a key pair to two separate files: one for the public key and one for the private key. |
| `void hsc_free_master_key_pair(hsc_master_key_pair** kp)` | **(Must be called)** Securely frees a master key pair. It **first wipes the secure memory holding the private key** before freeing the structure itself, preventing sensitive information from lingering in memory. |

---

#### 3. PKI & Certificate Management

This set of APIs handles all operations related to Public Key Infrastructure (PKI) and is central to establishing a chain of trust.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_generate_csr(const hsc_master_key_pair* mkp, const char* username, char** out_csr_pem)` | Generates a PEM-formatted Certificate Signing Request (CSR) using the given master key pair and username. The caller needs to submit this CSR to a Certificate Authority (CA) to be signed, in order to obtain a formal X.509 certificate. The function allocates memory for `out_csr_pem`, which must be freed using `hsc_free_pem_string`. |
| `void hsc_free_pem_string(char* pem_string)` | Frees the memory allocated for the PEM string by `hsc_generate_csr`. |
| `int hsc_verify_user_certificate(const char* user_cert_pem, const char* trusted_ca_cert_pem, const char* expected_username)` | **(Core security function)** Performs a complete and strict validation of a user certificate. This function checks all of the following:<br>1. **Signature Chain**: Whether the user certificate was signed by the trusted CA certificate.<br>2. **Validity Period**: Whether the certificate is currently within its validity period.<br>3. **Subject Match**: Whether the certificate's Common Name (CN) matches the expected username.<br>4. **Revocation Status**: **Strictly checks** if the certificate has been revoked via OCSP. If the OCSP check fails (e.g., due to a network issue), the validation will also fail (a **fail-closed** policy). |
| `int hsc_extract_public_key_from_cert(const char* user_cert_pem, unsigned char* public_key_out)` | Extracts the raw, 32-byte Ed25519 public key from a certificate that has **already been verified**. This is the standard way to obtain a trusted public key before communicating with another user. |

---

#### 4. Key Encapsulation (Asymmetric Encryption)

This set of APIs is used for a critical step in hybrid encryption: securely exchanging a symmetric session key.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_encapsulate_session_key(...)` | **(Asymmetric Encryption)** Encapsulates (or "wraps") a session key. It uses the recipient's public key and the sender's private key to encrypt an ephemeral session key with X25519. Only the intended recipient can decrypt it. |
| `int hsc_decapsulate_session_key(...)` | **(Asymmetric Decryption)** Decapsulates a session key. The recipient uses the sender's public key and their own private key to decrypt the encapsulated session key, recovering the original plaintext session key. |

---

#### 5. Single-Part AEAD Symmetric Encryption

Suitable for encrypting smaller, independent, single blocks of data.

| Function Signature | Purpose |
| :--- | :--- |
| `int hsc_aead_encrypt(...)` | Encrypts a piece of data using **Authenticated Encryption with Associated Data (AEAD)** with a given symmetric key (such as a session key recovered via decapsulation). The output ciphertext includes not only the encrypted data but also an authentication tag to prevent tampering. |
| `int hsc_aead_decrypt(...)` | Decrypts and verifies ciphertext generated by `hsc_aead_encrypt`. If the ciphertext has been tampered with in any way during transit, decryption will fail. |

---

#### 6. Streaming Symmetric Encryption

This set of APIs is designed specifically for large files, allowing data to be processed in chunks with a low memory footprint.

| Function Signature | Purpose |
| :--- | :--- |
| `hsc_crypto_stream_state* hsc_crypto_stream_state_new_push(...)` | Creates and initializes an **encryption stream**. It generates a stream header, which needs to be saved and sent to the recipient along with the encrypted data. |
| `hsc_crypto_stream_state* hsc_crypto_stream_state_new_pull(...)` | Creates and initializes a **decryption stream** using the received stream header. |
| `void hsc_crypto_stream_state_free(hsc_crypto_stream_state** state)` | Securely frees the state object for an encryption or decryption stream. |
| `int hsc_crypto_stream_push(...)` | Encrypts a chunk of data in the stream. This function can be called in a loop to process an entire large file. The final chunk requires the special `HSC_STREAM_TAG_FINAL` tag. |
| `int hsc_crypto_stream_pull(...)` | Decrypts a chunk of data from the stream. It also verifies the integrity of each chunk; if any chunk has been tampered with, the function will fail. |

---

#### 7. Secure Memory Management

Exposes `libsodium`'s secure memory functions directly to the library user, which is a highly convenient and important feature.

| Function Signature | Purpose |
| :--- | :--- |
| `void* hsc_secure_alloc(size_t size)` | Allocates a block of protected memory that cannot be swapped to disk by the OS. It is **strongly recommended** for storing any sensitive plaintext data, such as decrypted session keys or file contents. |
| `void hsc_secure_free(void* ptr)` | Securely frees memory allocated by `hsc_secure_alloc`. Before freeing, it **thoroughly wipes the memory** with zeros. |