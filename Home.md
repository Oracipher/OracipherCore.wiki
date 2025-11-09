# **Welcome to the Oracore Wiki!**

Oracore is an encryption project dedicated to ensuring information security at the code level. It provides a high-level, secure C library designed to simplify the implementation of end-to-end encryption.

If you find this project helpful or like it, please consider giving it a Star ⭐!

## **Core Features**

*   **High-Level Abstraction**: Encapsulates complex cryptographic operations into a simple and easy-to-use API.
*   **End-to-End Encryption**: Ensures data remains encrypted throughout its entire journey from sender to receiver.
*   **Secure and Reliable**: Built upon industry-standard, robust cryptographic libraries like `libsodium` and `OpenSSL (v3+)`.
*   **Clear Workflow**: Provides a well-defined process for encryption and decryption, reducing integration complexity.

## **Quick Start: A Practical Workflow Guide**

To use Oracore in your project, you need to follow these core steps. The `src/main.c` and `cli.c` files serve as perfect examples of this workflow.

---

### **Phase 1: Initialization (One-Time Setup)**

Each user must complete the following initialization steps before first use:

1.  **Generate Master Key Pair**: Create a unique public and private key pair for each user.
    *   `hsc_generate_master_key_pair()`

2.  **Generate Certificate Signing Request (CSR)**: Use your private key and username to generate a CSR.
    *   `hsc_generate_csr()`

3.  **Obtain a Signed Certificate**: Submit the CSR to your Certificate Authority (CA) to receive a signed certificate in `.pem` format.

---

### **Phase 2: Sender (Alice) Encrypts a File**

When Alice needs to send an encrypted file to Bob, she should perform the following actions:

1.  **Generate a Session Key**: Create a one-time random key for this specific communication session.
    *   `hsc_random_bytes()`

2.  **Encrypt the File**: Use the session key to encrypt your data. You can choose between:
    *   **Streaming Encryption API**: `hsc_crypto_stream_...` (Ideal for large files or streaming data).
    *   **One-Shot Encryption API**: `hsc_aead_encrypt` (Suitable for small files or single data blocks).

3.  **Verify Recipient's Identity**: **[Critical Security Step]** Use a trusted CA certificate to verify Bob's certificate. **If this verification fails, you must abort the operation immediately!**
    *   `hsc_verify_user_certificate()`

4.  **Extract Public Key**: Extract Bob's public key from his verified certificate.
    *   `hsc_extract_public_key_from_cert()`

5.  **Encapsulate the Session Key**: Encrypt the session key (generated in step 1) using Bob's public key and Alice's own private key.
    *   `hsc_encapsulate_session_key()`

6.  **Send the Packet**: Send the encrypted file and the encapsulated session key together to Bob.

---

### **Phase 3: Receiver (Bob) Decrypts the File**

When Bob receives the encrypted packet from Alice, he needs to perform the following steps to decrypt it:

1.  **Extract Sender's Public Key**: Extract Alice's public key from her certificate. As a best practice, Bob should also verify the validity of Alice's certificate at this stage.
    *   `hsc_extract_public_key_from_cert()`

2.  **Decapsulate the Session Key**: **[Core Decryption Step]** Use Alice's public key and **Bob's own private key** to decrypt the received "encapsulated session key" and recover the original session key.
    *   `hsc_decapsulate_session_key()`

3.  **Decrypt the File**: Use the recovered session key to call the corresponding decryption function.
    *   `hsc_crypto_stream_pull()` or `hsc_aead_decrypt()`

4.  **Secure Cleanup**: After the operation is complete, securely destroy the session key in memory to prevent potential leaks.
    *   `hsc_secure_free()`

## **Dependencies and Build**

### **Prerequisites**

Before compiling and deploying, please ensure that the development packages for the following libraries are installed on your system:
*   `libsodium`
*   `OpenSSL (v3+)`
*   `libcurl`

### **Building the Project**

A `Makefile` is provided for your convenience. You can build the project with simple commands:

*   **Build All Components**:
    ```bash
    make all
    ```
    This command compiles the core library, demo programs, and command-line tools.

*   **Run Tests**: **[Required]**
    ```bash
    make run-tests
    ```
    Running tests is essential to ensure the library functions correctly in your environment.

### **Integration**

When integrating `Oracore` into your own project, please follow these two steps:

1.  **Include the Header File**:
    ```c
    #include "hsc_kernel.h"
    ```

2.  **Link the Libraries**:
    During the linking phase, you need to link against the `Oracore` core library and its dependencies:
    ```
    -lhsc_kernel -lsodium -lssl -lcrypto -lcurl
    ```

## **API Core Functions**

For detailed information on API usage and function parameters, please refer to the relevant pages of this Wiki (or future documentation links).

## **License**

This project is distributed under a **dual-license** model. Please read the terms carefully before use:

*   **For Open Source Projects (AGPLv3)**:
    If your project is open source and you are willing to release it under the **AGPLv3** license, you may use Oracore for free.

*   **For Closed-Source Commercial Products**:
    If your project is a **closed-source commercial product**, you **must** contact the author to obtain a commercial license.