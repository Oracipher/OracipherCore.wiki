Welcome to the Oracore wiki!

This is an encryption project that strives to ensure information security at the code level.

Provides a high-level, secure C library for implementing end-to-end encryption.

If this is helpful or you like it, hope you can give me a little star.

1. If you need to use this project, here are the practical workflow instructions you need to follow.

`src/main.c` and `cli.c` perfectly demonstrate this process. Here is the logic you need to implement in your own code:

Phase 1: Initialization (One-time)

* Each user needs to generate their own master key pair (`hsc_generate_master_key_pair`).

* Each user needs to generate a CSR (`hsc_generate_csr`) using their private key and username.

* Submit the CSR to your CA to obtain a signed certificate (`.pem`).


Phase 2: Sender (Alice) Encrypts Files for Bob

**Generate Session Key**: Create a one-time random key (`hsc_random_bytes`).

**Encrypt Files**: Use this session key to encrypt your data via the **streaming encryption API** (`hsc_crypto_stream_...`) or the **single-time encryption API** (`hsc_aead_encrypt`).

**Verify Recipient**: **[Critical Security Step]** Call `hsc_verify_user_certificate` to verify Bob's certificate using a CA certificate you trust. **If this step fails, the operation must be aborted!** ******Extract Public Key:** Extract Bob's public key from his verified certificate (`hsc_extract_public_key_from_cert`).

****Encapsulate Session Key:** Call `hsc_encapsulate_session_key`, inputting Bob's public key and Alice's private key, to encrypt the session key generated in step one.

**Send Packet:** Send the encrypted data and the encapsulated session key together to Bob.

**Stage Three:** Receiver (Bob) Decrypts the File

****Extract Sender's Public Key:** Bob extracts Alice's public key from the received certificate (`hsc_extract_public_key_from_cert`). (Bob can also verify Alice's certificate first, which is best practice.) **Decapsulating the Session Key:** **[Core Decryption Steps]** Call `hsc_decapsulate_session_key`, input Alice's public key and **Bob's own private key**, to decrypt the received "capsulated session key" and recover the original session key.

**Decrypting the File:** Use the recovered session key to call the corresponding decryption function (`hsc_crypto_stream_pull` or `hsc_aead_decrypt`) to decrypt the file data.

**Security Cleanup:** Use `hsc_secure_free` to destroy the session key in memory.

2. Dependencies and Builds

* **Dependencies:** You need to ensure that the development packages for `libsodium`, `OpenSSL (v3+)`, and `libcurl` are installed on your system or deployment environment.

* **Build:** The `Makefile` has already prepared everything for you.

* `make all`: Compiles the libraries, demo programs, and CLI tools.

* `make run-tests`: **Required**. This ensures the libraries function correctly in your environment.

* **Integration:** In your project, you need to:

* Include the header file `#include "hsc_kernel.h"`.

* Link with `-lhsc_kernel` and the library's dependency `-lsodium -lssl -lcrypto -lcurl`.

3. API core functions

Detailed information is available on the project's wiki; please refer to it yourself.

4. License

You need to understand the **dual-license** model of this project:

* If your project is open source and you are willing to release it under the **AGPLv3** license, then you can use it for free.

* If your project is a **closed-source commercial product**, you **must** contact the author to obtain a commercial license.
