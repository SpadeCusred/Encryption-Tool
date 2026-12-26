Encryption Tool

Encryption Tool is a small, interactive Python command-line program for encrypting and decrypting text or files with cryptography.fernet.Fernet.

The program creates a single key file, then uses that key for both operations. It is intended as a simple local utility; it does not provide accounts, password storage, network services, or a graphical interface.

Features

Generate a Fernet key and save it as secret.key
Encrypt text entered at the prompt
Decrypt Fernet-encrypted text entered at the prompt
Encrypt a file to a copy with an .enc suffix
Decrypt an .enc file back to a file without the .enc suffix

Prerequisites

Python 3
The cryptography package

Install the package with:

python -m pip install cryptography

Running the program

From the repository directory, run:

python "Encryption tool"

The program prints a menu with choices 1 through 6:

Generate a new key
Encrypt a message
Decrypt a message
Encrypt a file
Decrypt a file
Quit

Choose 1 first to create secret.key. If secret.key already exists, the other choices will load that key from the current working directory.

Text usage

Generate a key with menu choice 1.
Choose 2 and enter the text to encrypt.
Copy the printed encrypted value.
Choose 3, paste the encrypted value, and press Enter to decrypt it.

The encrypted text is printed as a string and must be copied exactly, without surrounding quotes or altered characters.

File usage

To encrypt a file, choose 4 and enter its path. The program creates an encrypted copy at:

<original path>.enc

For example, notes.txt becomes notes.txt.enc.

To decrypt a file, choose 5 and enter the path to the .enc file. The program removes the final .enc suffix and writes the decrypted content to that output path.

For example, notes.txt.enc becomes notes.txt.

Key and data limitations

secret.key is a plaintext key file. Back it up securely and do not share or commit it.
Keep the same key for encryption and later decryption. A generated key must not be replaced or lost if the encrypted data must remain accessible.
Generating another key replaces secret.key; it does not re-encrypt existing data.
Wrong keys and invalid ciphertext produce decryption errors.
File operations use the path relative to or absolute from the shell's working directory. The key file is also looked up in the working directory.
Encrypting a file adds a copy rather than replacing the original.
Decrypting a file writes the result to a path derived from the input name. Existing output files may be overwritten.
This utility has no password-based key derivation, key rotation, key recovery, secure deletion, metadata protection, file integrity workflow, or command-line arguments.
