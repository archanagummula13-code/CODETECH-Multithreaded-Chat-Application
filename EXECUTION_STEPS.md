# Execution Steps

## 1. Compile the Server

Open a terminal in the project root and run:

```bash
javac -d out src/ChatServer.java src/ClientHandler.java
```

## 2. Run the Server

```bash
java -cp out ChatServer
```

Expected server startup:

```text
Chat server started on port 5000.
Waiting for clients...
```

## 3. Compile the Client

In another terminal, run:

```bash
javac -d out src/ChatClient.java
```

You can also compile the full project at once:

```bash
javac -d out src/*.java
```

## 4. Run Multiple Clients

Open two or more separate terminals and run this command in each one:

```bash
java -cp out ChatClient
```

Each client will connect to `localhost` on port `5000`.

## 5. Demonstrate Chat Communication

Example demonstration:

1. Start the server.
2. Start Client 1 and enter username `Alice`.
3. Start Client 2 and enter username `Bob`.
4. Send a message from Alice:

   ```text
   Hello Bob!
   ```

5. Send a message from Bob:

   ```text
   Hi Alice, the chat is working.
   ```

6. Start Client 3 and enter username `Charlie`.
7. Observe join notifications on all clients.
8. Type `/exit` in one client terminal.
9. Observe the leave notification on remaining clients.

## Optional Custom Port

Run server on port `6000`:

```bash
java -cp out ChatServer 6000
```

Run client on port `6000`:

```bash
java -cp out ChatClient localhost 6000
```
