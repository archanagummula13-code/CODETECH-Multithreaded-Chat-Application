# Multithreaded Client-Server Chat Application Using Java Sockets

CODTECH Internship Task-3 project: a console-based real-time chat application built with Java Sockets and Multithreading.

## Project Overview

This project demonstrates a client-server chat system where multiple clients connect to one server and exchange messages in real time. The server accepts many clients using `ServerSocket`, assigns each connected client to a separate thread, and broadcasts every message to all active users.

## Features

- Multiple clients can connect simultaneously.
- Real-time message broadcasting.
- Usernames are displayed with each message.
- Join and leave notifications.
- Graceful client disconnection using `/exit`.
- Proper exception handling for network and input/output errors.
- Clean object-oriented structure with separate server, client, and handler classes.

## Project Structure

```text
CODETECH Task3/
|-- src/
|   |-- ChatServer.java
|   |-- ClientHandler.java
|   `-- ChatClient.java
|-- DOCUMENTATION.md
|-- SAMPLE_OUTPUT.md
|-- VIVA_QA.md
|-- PPT_CONTENT.md
|-- SUBMISSION_CONTENT.md
`-- README.md
```

## Installation Steps

1. Install JDK 8 or later.
2. Open the project folder in VS Code or any Java IDE.
3. Open a terminal inside the project root.
4. Compile the Java source files.

## Compilation Commands

Compile all files:

```bash
javac -d out src/*.java
```

Compile server-related files only:

```bash
javac -d out src/ChatServer.java src/ClientHandler.java
```

Compile client only:

```bash
javac -d out src/ChatClient.java
```

## Execution Commands

Run the server:

```bash
java -cp out ChatServer
```

Run the server on a custom port:

```bash
java -cp out ChatServer 6000
```

Run a client:

```bash
java -cp out ChatClient
```

Run a client with custom host and port:

```bash
java -cp out ChatClient localhost 6000
```

## Sample Usage

1. Start the server in one terminal.
2. Open two or more new terminals.
3. Run `java -cp out ChatClient` in each client terminal.
4. Enter a username when prompted.
5. Send messages from any client.
6. Type `/exit` to leave the chat.

## Expected Output

Server terminal:

```text
Chat server started on port 5000.
Waiting for clients...
Alice connected from /127.0.0.1. Active clients: 1
Bob connected from /127.0.0.1. Active clients: 2
Bob disconnected. Active clients: 1
```

Client terminal:

```text
Connected to chat server at localhost:5000.
Enter your username:
Alice
Welcome, Alice! Type /exit to leave the chat.
[SERVER] Alice joined the chat.
[SERVER] Bob joined the chat.
[Bob] Hello Alice!
```

## Future Improvements

- Private one-to-one messaging.
- GUI using JavaFX or Swing.
- Chat rooms or groups.
- Message timestamps.
- User authentication.
- Chat history storage using a database.
- Encrypted communication using SSL sockets.
