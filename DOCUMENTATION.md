# Multithreaded Client-Server Chat Application Using Java Sockets

## 1. Title

Multithreaded Client-Server Chat Application Using Java Sockets

## 2. Abstract

This project is a Java-based real-time chat application that uses socket programming and multithreading. A central server accepts multiple client connections, creates a separate thread for each client, and broadcasts messages to all connected users. The project demonstrates practical use of `Socket`, `ServerSocket`, threads, input/output streams, TCP communication, and exception handling.

## 3. Objective

The objective is to build a fully functional client-server chat system where multiple users can communicate simultaneously in real time using Java networking concepts.

## 4. Introduction

Chat applications are common examples of network-based communication systems. They require a server to manage connections and clients to send or receive messages. This project implements a console-based chat application using Java Sockets. The server runs continuously and listens for incoming clients. Each client can send messages that are broadcast to every connected user.

## 5. Problem Statement

Design and implement a Java application that allows multiple clients to connect to a server and exchange messages in real time. The system must handle clients concurrently, display usernames, broadcast messages, and manage disconnections gracefully.

## 6. Scope of the Project

The project focuses on local-area or localhost-based real-time text communication. It can be used to understand socket programming, server-client architecture, thread handling, and message broadcasting. The scope includes console-based communication and does not include authentication, encryption, or persistent storage.

## 7. Features

- Multi-client chat support.
- Dedicated thread for each connected client.
- Real-time message exchange.
- Broadcast messages to all clients.
- Username-based message display.
- Join and leave notifications.
- Graceful exit using `/exit`.
- Exception handling for network errors.
- Modular object-oriented code.

## 8. System Requirements

The application requires a Java-supported operating system, a JDK installation, and a terminal or IDE for compiling and running Java programs.

## 9. Hardware Requirements

- Processor: Dual-core processor or higher.
- RAM: Minimum 2 GB.
- Storage: Minimum 100 MB free space.
- Network: Localhost or LAN connection.

## 10. Software Requirements

- Operating System: Windows, Linux, or macOS.
- Java Development Kit: JDK 8 or later.
- IDE: VS Code, IntelliJ IDEA, Eclipse, or terminal.

## 11. Technologies Used

- Java
- Socket programming
- `Socket` class
- `ServerSocket` class
- Multithreading
- TCP/IP networking
- Java I/O streams

## 12. System Architecture

The system follows client-server architecture. The server listens on a fixed port and waits for client connections. When a client connects, the server creates a `ClientHandler` thread for that client. Clients send messages to the server, and the server broadcasts those messages to all connected clients.

```text
Client 1  \
Client 2   ---> ChatServer ---> Broadcast to all clients
Client 3  /
```

## 13. Working Methodology

1. The server starts and listens on port `5000`.
2. A client connects using the server host and port.
3. The server creates a new `ClientHandler` thread.
4. The client enters a username.
5. The server announces the new user to all clients.
6. Messages from any client are sent to the server.
7. The server broadcasts messages to all connected clients.
8. When a user types `/exit`, the client disconnects gracefully.

## 14. Class Diagram Explanation

```text
+----------------+
| ChatServer     |
+----------------+
| port           |
| clients        |
+----------------+
| start()        |
| broadcast()    |
| removeClient() |
+----------------+
        |
        | manages
        v
+----------------+
| ClientHandler  |
+----------------+
| socket         |
| server         |
| username       |
+----------------+
| run()          |
| sendMessage()  |
| disconnect()   |
+----------------+

+----------------+
| ChatClient     |
+----------------+
| host           |
| port           |
+----------------+
| start()        |
| listenForMessages() |
+----------------+
```

`ChatServer` manages active users and broadcasts messages. `ClientHandler` handles one client connection in a separate thread. `ChatClient` connects to the server and manages user input and incoming messages.

## 15. Communication Flow

Client input is sent through a socket output stream to the server. The server reads the message through the corresponding `ClientHandler`. The server then forwards the formatted message to every active client using each handler's output stream.

## 16. Implementation Details

The server uses `ServerSocket` to listen for new connections. For every accepted `Socket`, it creates and starts a `ClientHandler`. The active clients are stored in a synchronized set to support safe access from multiple threads. The client uses one thread to listen for server messages while the main thread reads keyboard input.

## 17. Code Explanation

- `ChatServer.java`: Starts the server, accepts new clients, stores connected clients, and broadcasts messages.
- `ClientHandler.java`: Handles username input, receives messages from a client, sends messages to the client, and handles disconnection.
- `ChatClient.java`: Connects to the server, sends user input, and receives messages through a background listener thread.

## 18. Output Explanation

The server console displays startup information, client connection messages, and disconnection messages. Client consoles display welcome messages, join notifications, chat messages, and leave notifications.

## 19. Advantages

- Simple and easy to understand.
- Demonstrates core Java networking.
- Supports multiple users concurrently.
- Uses object-oriented design.
- Can be extended into a GUI or database-backed system.

## 20. Limitations

- Console-based interface only.
- No authentication.
- No encryption.
- No private messaging.
- Chat history is not stored.
- Designed mainly for localhost or LAN demonstration.

## 21. Future Enhancements

- Add GUI using JavaFX or Swing.
- Add login and user authentication.
- Add private messaging.
- Add chat rooms.
- Store chat history in a database.
- Add timestamps.
- Use SSL for secure communication.

## 22. Conclusion

This project successfully implements a multithreaded chat application using Java Sockets. It demonstrates how a server can handle multiple clients concurrently and broadcast real-time messages. The project is suitable for learning networking, multithreading, and client-server application development in Java.
