Telnet vs SSH: 
Definitions
===============
Telnet (Telecommunications and Networks) and SSH (Secure SHell) are general-purpose client-server applications that allow users to interact with remote systems.

Telnet
=======
Telnet is practically as old as the Internet itself. It was launched alongside the Net in 1969 and is used by purists to this day.

Telnet is an application protocol that helps users communicate with a remote system. It uses a text-based interface to create a virtual terminal, allowing administrators to access applications on other devices.

SSH
=====
SSH serves the same primary function as Telnet but does so in a more secure way. This protocol provides secure access even on unsecured networks, eliminating many of Telnet's vulnerabilities.

With SSH, administrators can log into remote devices, execute commands, move files between devices, and more.


<img width="761" alt="Screenshot 2023-11-16 at 11 54 38 AM" src="https://github.com/shaju786222/Telnet-vs-SSH/assets/40295183/95327c0e-5f20-43d1-844a-392178249053">

Operation
=========
Telnet
=======

Telnet requires a server application on the remote system you want to manage, and the client application installed on the local machine.

Telnet uses the TCP protocol and port 23 to establish a connection with a remote system. This system then acts as a Telnet server and can receive commands. Commands are sent using the NVT (Network Virtual Terminal) format, received and interpreted by the [server, and sent to the appropriate application.

SSH
====

SSH starts by establishing a secure connection to the server through port 22 (although you can change the port number). With key-based authentication, after the client verifies the server, a session key is generated and sent to both client and the server. This key encrypts the traffic for the ongoing session.

Finally, the server verifies the client using an SSH key pair generated. Once the client is authenticated, an encrypted connection is established, and the two systems securely exchange data.

Security
========
Telnet

Telnet doesn't use any security mechanisms or protocols when sending data. This makes it highly vulnerable unless it is used on private, trusted networks.

SSH

When SSD sessions use key-pairs for authentication, it is extremely difficult to decrypt and read the exchanged data. This makes SSH a highly secure way of transferring data over unsecured networks.

Authentication
Telnet

Telnet doesn't use any authentication mechanisms when establishing a connection.

SSH

The most common and secure SSH authentication is public key authentication. When an SSH key pair is generated, the client holds the private key, while the public key is sent to a server. If a client tries to access a server using SSH, the server authenticates the client by comparing the public key to the private key. If the keys match, the two systems can establish a secure connection.

When to Use Telnet?
===================
Since SSH is vastly more secure than Telnet, there are two cases when it is recommended to use Telnet over SSH:

When working on trusted networks (such as LANs) that are not connected to the Internet.
When working with devices that don't support SSH.
Telnet's lack of security stops being an issue in these cases, while lower bandwidth usage becomes a benefit.

When to Use SSH?
===============
Due to its highly secure nature, you should use SSH whenever you want to connect to a remote system over the Internet.

SSH also offers more functionality than Telnet, such as secure file transfer and [port forwarding](https://phoenixnap.com/kb/ssh-port-forwarding).
