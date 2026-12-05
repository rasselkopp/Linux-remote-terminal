
Linux Remote Terminal

An experimental remote terminal implementation written in C for Linux.

The project started as an experiment to explore Linux real-time signals and asynchronous communication mechanisms in a practical application. A remote terminal turned out to be an interesting use case, combining process management, pseudoterminals, network communication and cryptography.

Over time, the project evolved into a more comprehensive exploration of Linux system programming and secure communication. It was also used to investigate and implement the OpenSSL 3.0 EVP API, replacing older cryptographic interfaces.

This project is experimental and intended for educational and development purposes. It is not hardened or recommended for production use.
Features

    Remote terminal communication over TCP
    Process management using fork()
    Pseudoterminal handling
    Linux real-time signal handling
    Asynchronous I/O
    Custom communication protocol
    RSA-OAEP with SHA-256
    AES-256-GCM authenticated encryption
    SHA-256 server fingerprint calculation
    OpenSSL 3.0 EVP API

Technical Overview

The application consists of a client and a server communicating over a TCP connection.

The server creates a pseudoterminal for the remote shell session and handles terminal input and output. The client provides the local terminal interface and forwards user input to the server.

The communication layer implements a custom protocol on top of TCP, including message framing and buffering to handle the stream-oriented nature of TCP.
Linux System Programming

The project makes use of several Linux and POSIX interfaces:
Interface	Purpose
fork()	Process creation
Pseudoterminals (/dev/ptmx)	Remote terminal sessions
File descriptors	I/O management
Linux real-time signals	Asynchronous event handling
TCP sockets	Network communication
termios	Terminal configuration
ioctl()	Terminal control
Cryptography

Cryptographic operations are implemented using OpenSSL 3.0 and its EVP interfaces.

The implementation uses:

    RSA-OAEP / SHA-256: Protection of the session key.
    AES-256-GCM: Authenticated encryption of communication data.
    SHA-256: Calculation of server key fingerprints.

AES-GCM provides both confidentiality and integrity protection for encrypted messages.

The client maintains known server fingerprints to support server identity verification.
Requirements

    Linux
    GCC or another compatible C compiler
    GNU Make
    OpenSSL 3.0 or later
    OpenSSL development headers

Build

Clone the repository:
bash

git clone https://github.com/rasselkopp/linux-remote-terminal.git
cd linux-remote-terminal

Compile the project:
bash

make

Refer to the Makefile and source code for the available build targets.
Project Structure

The project currently consists of separate client and server implementations.

    client.c – Client-side terminal and communication handling.
    server.c – Server-side connection and pseudoterminal handling.
    Makefile – Build configuration.

Security Considerations

This project is an experimental implementation and should not be considered a replacement for established remote access solutions such as OpenSSH.

Although cryptographic mechanisms are used, the complete implementation has not undergone a comprehensive security review.

In particular, authentication, protocol design, error handling, process isolation and privilege management require further development and review.

Do not expose this application to untrusted networks or use it to access production systems.
