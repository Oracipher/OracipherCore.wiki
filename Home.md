# **Welcome to the Oracipher Core Wiki!**

Oracipher Core is a high-security hybrid encryption kernel library written in C11. It is dedicated to ensuring information security at the code level by providing a high-level, secure, and easy-to-use API for implementing end-to-end encryption workflows.

If you find this project helpful or like its security-first design, please consider giving it a Star ⭐!

## **Core Features**

*   **High-Level Abstraction**: Encapsulates complex cryptographic operations from libraries like Libsodium and OpenSSL into a simple, unified, and easy-to-use API.
*   **End-to-End Encryption**: Guarantees data confidentiality and integrity from the moment it leaves the sender until it is decrypted by the intended receiver.
*   **Secure and Reliable**: Built upon industry-leading, robust, and vetted cryptographic libraries: `libsodium`, `OpenSSL (v3.0+)`, and `libcurl`.
*   **Strict PKI and Certificate Validation**: Implements a mandatory, "fail-closed" certificate verification process, including real-time OCSP revocation checks.
*   **Decoupled Logging System**: Features a flexible callback-based logging mechanism, giving client applications complete control over log handling.

## **Quick Start: A Practical Workflow Guide**

To use Oracipher Core in your project, you must follow a specific workflow. The `src/main.c` (API demo) and `src/cli.c` (command-line tool) files serve as complete, working examples of this process.

---

### **Phase 0: Library Initialization (Application Lifecycle)**

These steps are required for any application linking against the library.

1.  **Initialize the Library**: At your application's startup, you **must** call `hsc_init()` to initialize all underlying cryptographic subsystems, including loading the critical security pepper.
    *   `hsc_init()`

2.  **Set Up Logging (Optional but Recommended)**: Register a callback function to receive detailed log messages from the library.
    *   `hsc_set_log_callback()`

3.  **Global Cleanup**: Before your application exits, you **must** call `hsc_cleanup()` to securely free all global resources, including the pepper in memory.
    *   `hsc_cleanup()`

---

### **Phase 1: User Initialization (One-Time Setup)**

Each user of your application must perform these steps once to establish their identity.

1.  **Generate Master Key Pair**: Create a unique Ed25519 public and private key pair for each user.
    *   `hsc_generate_master_key_pair()`

2.  **Generate Certificate Signing Request (CSR)**: Use the private key and a unique identifier (e.g., username or email) to generate a CSR.
    *   `hsc_generate_csr()`

3.  **Obtain a Signed Certificate**: Submit the CSR to your Certificate Authority (CA) to receive a signed X.509 certificate in `.pem` format. This certificate cryptographically binds the user's identity to their public key.

---

### **Phase 2: Sender (Alice) Encrypts Data**

When Alice wants to send encrypted data to Bob, she performs the following actions:

1.  **Generate a Session Key**: Create a cryptographically secure, random, one-time key for this specific session.
    *   `hsc_random_bytes()`

2.  **Encrypt the Data**: Use the session key to symmetrically encrypt the plaintext data.
    *   **Streaming API**: Use the `hsc_crypto_stream_...` functions for large files or streaming data.
    *   **One-Shot API**: Use `hsc_aead_encrypt` for small, single blocks of data.

3.  **Verify Recipient's Certificate**: **[Critical Security Step]** Use a trusted CA certificate to fully validate Bob's certificate. This step verifies his identity and checks if his certificate has been revoked. **If this verification fails, you must abort the operation immediately.**
    *   `hsc_verify_user_certificate()`

4.  **Extract Recipient's Public Key**: Only after successful verification, extract Bob's public key from his certificate.
    *   `hsc_extract_public_key_from_cert()`

5.  **Encapsulate the Session Key**: Asymmetrically encrypt the session key (from Step 1) using Bob's public key and Alice's own private key. This process is also known as a Key Encapsulation Mechanism (KEM).
    *   `hsc_encapsulate_session_key()`

6.  **Transmit the Packet**: Send the encrypted data and the encapsulated session key together to Bob.

---

### **Phase 3: Receiver (Bob) Decrypts Data**

When Bob receives the packet from Alice, he performs these steps:

1.  **Extract Sender's Public Key**: Extract Alice's public key from her certificate. As a best practice, Bob should also verify Alice's certificate at this stage to ensure he is communicating with the real Alice.
    *   `hsc_extract_public_key_from_cert()`

2.  **Decapsulate the Session Key**: **[Core Decryption Step]** Use Alice's public key and **Bob's own private key** to decrypt the encapsulated session key. This recovers the original one-time session key.
    *   `hsc_decapsulate_session_key()`

3.  **Decrypt the Data**: Use the recovered session key to decrypt the main data payload using the corresponding symmetric decryption function.
    *   `hsc_crypto_stream_pull()` or `hsc_aead_decrypt()`

4.  **Secure Cleanup**: Once the decryption is complete and the session key is no longer needed, securely destroy it in memory.
    *   `hsc_secure_free()`

## **Dependencies and Build**

### **Prerequisites**

Before compiling, please ensure the development packages for the following libraries are installed on your system:
*   `libsodium`
*   `OpenSSL (v3.0 or newer)`
*   `libcurl`

### **Building the Project**

The project provides both **CMake** (recommended) and a traditional `Makefile`.

*   **Build with CMake (Recommended for cross-platform compatibility)**:
    ```bash
    mkdir build
    cd build
    cmake ..
    cmake --build .
    ```

*   **Build with Make**:
    ```bash
    # Build all components (library, demo, CLI tool)
    make all

    # Run the essential test suite
    make run-tests
    ```

### **Integration**

To integrate `Oracipher Core` into your own project:

1.  **Include the Header File**:
    ```c
    #include "hsc_kernel.h"
    ```

2.  **Link the Libraries**:
    During the linking phase, you must link against the `hsc_kernel` library and its dependencies:
    ```
    -lhsc_kernel -lsodium -lssl -lcrypto -lcurl
    ```

## **License**

This project is distributed under a **dual-license** model. Please read the terms carefully before use:

*   **For Open Source Projects (AGPLv3)**:
    You may use Oracipher Core for free in any open-source project, provided that your project is also licensed under the **GNU Affero General Public License v3.0 (AGPLv3)**.

*   **For Closed-Source Commercial Products**:
    If you intend to use Oracipher Core in a **closed-source commercial product, application, or service**, you **must** contact the author to obtain a commercial license.