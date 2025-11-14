### **Oracipher Core: Comprehensive Build & Integration Guide**

This guide provides detailed instructions for developers on how to compile, test, and integrate the Oracipher Core library into their own applications.

---

#### **1. Prerequisites & Dependencies**

Before you begin, you must have a C11-compliant compiler (GCC or Clang) and the development packages for the library's core dependencies installed on your system.

*   **Build Tools**: `make` and `cmake` (version 3.12+)
*   **Libraries**:
    *   `libsodium`
    *   `OpenSSL` (version 3.0 or newer is required)
    *   `libcurl`

**Installation on Common Platforms:**

*   **Debian / Ubuntu:**
    ```bash
    sudo apt-get update
    sudo apt-get install build-essential cmake pkg-config libsodium-dev libssl-dev libcurl4-openssl-dev
    ```
*   **Fedora / RHEL / CentOS:**
    ```bash
    sudo dnf install gcc cmake pkgconfig libsodium-devel openssl-devel libcurl-devel
    ```
*   **macOS (using Homebrew):**
    ```bash
    brew install cmake pkg-config libsodium openssl@3 curl
    ```
*   **Windows (using MSYS2):**
    *We strongly recommend using the MSYS2 UCRT64 environment on Windows for the best compatibility.*
    ```bash
    pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-pkg-config mingw-w64-ucrt-x86_64-libsodium mingw-w64-ucrt-x86_64-openssl mingw-w64-ucrt-x86_64-curl
    ```

---

#### **2. Critical: Setting Up the Security Environment**

Oracipher Core is designed with a critical security feature: the **global security pepper**. This is a secret value used in key derivation that is **intentionally not included in the source code**. It **must** be provided at runtime via an environment variable.

**This step is mandatory before running any executable produced by this project (tests, CLI, demo, or your own application).**

1.  **Generate a Secure Pepper**: The pepper must be a 32-byte (64-character hexadecimal) random string. You can generate one easily using `openssl`:
    ```bash
    openssl rand -hex 32
    ```
    *Example Output:* `b1a37c8c9a2c11e9a2b00242ac130003b1a37c8c9a2c11e9a2b00242ac130003`

2.  **Set the Environment Variable**: Before running any program that uses the library, you must set the `HSC_PEPPER_HEX` variable.
    ```bash
    export HSC_PEPPER_HEX="YOUR_GENERATED_64_CHARACTER_HEX_STRING_HERE"
    ```
    The library will fail to initialize if this variable is not set or is malformed.

---

#### **3. Building the Project**

We provide two build systems. CMake is the recommended, modern, and most portable option.

##### **3.1 Building with CMake (Recommended Method)**

1.  **Create a build directory**: This is standard practice to keep the source tree clean.
    ```bash
    mkdir build
    cd build
    ```
2.  **Configure the project**: Run CMake from the build directory to generate the build files.
    ```bash
    cmake ..
    ```
3.  **Compile all targets**: Use the CMake build command.
    ```bash
    cmake --build .
    ```
    After a successful build, you will find:
    *   **Libraries** in `build/lib/` (e.g., `libhsc_kernel.so` or `hsc_kernel.dll`)
    *   **Executables** in `build/bin/` (e.g., `hsc_cli`, `hsc_demo`)

4.  **Run the test suite**: Use `ctest` to execute all defined tests.
    ```bash
    # Remember to set the pepper first!
    export HSC_PEPPER_HEX="..." 
    ctest --verbose
    ```

##### **3.2 Building with Make (Alternative Method)**

1.  **Compile all targets**:
    ```bash
    make all
    ```
2.  **Run the test suite**: The `Makefile` includes a special target that automatically provides a **non-secret test pepper** for the test run.
    ```bash
    make run-tests
    ```
3.  **Clean up**:
    ```bash
    make clean
    ```
    All binaries will be placed in the `bin/` directory.

---

#### **4. Integrating Oracipher Core into Your Project**

Once you have successfully built the library (`libhsc_kernel.so` or equivalent), you can link it into your own application.

##### **4.1 Example Application (`my_app/main.c`)**

First, let's assume you have a simple application that uses the library:

```c
// File: my_app/main.c
#include <stdio.h>
#include "hsc_kernel.h"

int main() {
    printf("Attempting to initialize Oracipher Core...\n");

    if (hsc_init() != HSC_OK) {
        fprintf(stderr, "Fatal: Oracipher Core initialization failed.\n");
        fprintf(stderr, "Please ensure the HSC_PEPPER_HEX environment variable is set correctly.\n");
        return 1;
    }

    printf("Oracipher Core initialized successfully!\n");

    // ... your application logic here ...

    hsc_cleanup();
    printf("Oracipher Core cleaned up.\n");
    return 0;
}
```

##### **4.2 Linking the Library**

You must tell your compiler where to find the `hsc_kernel.h` header and the compiled library file, and also link against all necessary dependencies.

**Method A: Integration with CMake (Recommended)**

If your project uses CMake, your `CMakeLists.txt` should look like this:

```cmake
# File: my_app/CMakeLists.txt
cmake_minimum_required(VERSION 3.12)
project(MyAwesomeApp C)

# Set the path to the Oracipher Core project directory
set(ORACORE_PROJECT_DIR /path/to/oracipher-core)

# Add the path to Oracipher Core's include directory
include_directories(${ORACORE_PROJECT_DIR}/include)

# Add the path to the compiled library
link_directories(${ORACORE_PROJECT_DIR}/build/lib) 

# Add your executable target
add_executable(my_awesome_app main.c)

# Link your executable against hsc_kernel and its dependencies
target_link_libraries(my_awesome_app PRIVATE 
    hsc_kernel 
    sodium 
    ssl 
    crypto 
    curl
)
```

**Method B: Manual Linking with GCC / Clang**

If you are compiling manually from the command line, you must provide the include paths, library paths, and all required library names.

```bash
gcc -o my_awesome_app my_app/main.c \
    -I/path/to/oracipher-core/include \
    -L/path/to/oracipher-core/build/lib \
    -lhsc_kernel -lsodium -lssl -lcrypto -lcurl
```
*   `-I/path/to/oracipher-core/include`: Tells the compiler where to find `hsc_kernel.h`.
*   `-L/path/to/oracipher-core/build/lib`: Tells the linker where to find `libhsc_kernel.so`.
*   `-lhsc_kernel -lsodium ...`: Specifies all the libraries that need to be linked.
    > **Note:** You must link against both `hsc_kernel` and its downstream dependencies (`sodium`, `ssl`, `crypto`, `curl`) because your application indirectly uses them through Oracipher Core.

---

#### **5. Final Integration Checklist**

When writing your application, remember these key points:

1.  **Call `hsc_init()` at startup and `hsc_cleanup()` at exit.** Your application will not work otherwise.
2.  **Ensure the `HSC_PEPPER_HEX` environment variable is set** in the environment where your final application will run. This is a runtime requirement.
3.  **Always check the return codes** of all Oracipher Core functions. A non-zero return value indicates an error that must be handled.
4.  **Use `hsc_secure_alloc()` and `hsc_secure_free()`** to handle any sensitive data (like decrypted session keys or plaintext) within your own application's memory.