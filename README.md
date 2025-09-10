# 0xc1ph3rl1nk

## Secure File Transfer Tool

**0xc1ph3rl1nk**, a secure file transfer tool designed by xsh4n4. This tool ensures your files are transferred safely and confidentially over the network using strong encryption methods.

### Features

- **AES-256 Encryption**: Ensures that your files are encrypted with one of the strongest encryption standards.
- **PBKDF2 Key Derivation**: Uses a robust key derivation function with salt and multiple iterations to protect your password.
- **User-Friendly Interface**: Simple and intuitive GUI built with Tkinter.
- **File Integrity**: Maintains file name and integrity during transfer.

### Why 0xc1ph3rl1nk?

Unlike other online file sharing tools that might expose your files to security vulnerabilities or data breaches, **0xc1ph3rl1nk** ensures end-to-end encryption. Your files are encrypted locally on your machine before being sent over the network, ensuring that only the intended recipient can decrypt and access them. It also works on all platforms, weather its an windows machine, linux, mac, or an android phone.

### Requirements

To run 0xc1ph3rl1nk, you need to have the following installed:

- Python 3.x
- Required Python libraries:
  - `tkinter`
  - `socket`
  - `cryptography`

### Installation

1. **Clone the Repository**:
    ```sh
    git clone https://github.com/xsh4n4/0xc1ph3rl1nk.git
    cd 0xc1ph3rl1nk
    ```

2. **Install the Required Libraries**:
    ```sh
    pip install cryptography
    ```
    ```sh
    pip install socket
    ```
    ```sh
    pip install tkinter
    ```

### Usage

1. **Run the Tool**:
    ```sh
    python 0xc1ph3rl1nk.py
    ```

2. **Sending a File**:
    - Open **0xc1ph3rl1nk** and select "Send".
    - Enter the recipient's host address and port.
    - Choose the file you want to send.
    - Enter a secure password.
    - Click "Execute" to send the file.

3. **Receiving a File**:
    - Open **0xc1ph3rl1nk** and select "Receive".
    - Enter the port to listen on.
    - Enter the password that the sender will use.
    - Click "Execute" to start listening for incoming files.

### Example Usage

#### Sending a File:

1. Start the **0xc1ph3rl1nk** tool.
2. Select "Send".
3. Enter the recipient's host (e.g., `192.168.1.4`).
4. Enter the port (e.g., `12345`).
5. Choose the file you want to send.
6. Enter a secure password (e.g., `mypassword`).
7. Click "Execute".

#### Receiving a File:

1. Start the **0xc1ph3rl1nk** tool.
2. Select "Receive".
3. Enter the port (e.g., `12345`).
4. Enter the same password used by the sender (e.g., `mypassword`).
5. Click "Execute".

### Security

**0xc1ph3rl1nk** employs several security mechanisms to ensure your files are safe:

- **AES-256 Encryption**: Strong encryption standard to protect your files.
- **PBKDF2 with HMAC-SHA256**: Robust key derivation function to secure your password.
- **IV (Initialization Vector)**: Random IV for each encryption session to ensure uniqueness.

### Screenshot

![Alt text](/screenshot/screenshot.jpg)

### Disclaimer

While **0xc1ph3rl1nk** provides strong encryption, it is essential to use a strong, unique password and ensure that the password is shared securely between sender and receiver. The security of the file transfer relies on the secrecy and complexity of the password used.

### Contact

For any issues, suggestions, or contributions, feel free to reach out or create an issue in the GitHub repository.

---

Thank you for using **0xc1ph3rl1nk**. Secure your file transfers with confidence!


