# 🛡️ Aizen Password Manager (AZPM)

> **"Fortress-grade security for your digital credentials."**

---

### 🏛️ Powerful Security Architecture
Our vault is engineered to withstand modern cyber threats by combining hardware-optimized compilation with industry-leading cryptographic standards.

* **🔐 AES-256-GCM Encryption:** Data is secured using **Galois/Counter Mode**. This provides total confidentiality while ensuring that any unauthorized external tampering with your `vault.json` is detected instantly, triggering a total decryption failure.
* **🔑 PBKDF2 Key Stretching:** Your master password undergoes **150,000 iterations** of hashing to derive a robust 256-bit encryption key. This makes brute-force attacks computationally unfeasible even for sophisticated hardware.
* **⚡ Cython Binary Compilation:** The core engine is **compiled into a native C binary** (`.so` / `.pyd`). This strips away all human-readable Python logic and bytecode, rendering your source code impenetrable to reverse engineering and tampering.

---

### 🚀 Premium Features

* **Minimalist CLI Interface:** Engineered for speed and efficiency in any terminal environment.
* **Multi-Account Support:** Seamlessly manage multiple credentials for the same service without conflicts.
* **Tamper-Proof Storage:** Your data is protected by cryptographic authentication tags, ensuring your vault remains in its original, secure state.

---

### 🛠️ Easy Installation & Setup

Follow these steps to quickly install and run Aizen Vault on your machine (Termux, Linux, or macOS):

#### Step 1: Clone the Repository
Open your terminal and run:
```bash
pkg update && pkg install clang python git
pip install pycryptodome cython colorama pyfiglet
git clone https://github.com/Aizen-404/Password_Manager
cd Password_Manager && python run.py

