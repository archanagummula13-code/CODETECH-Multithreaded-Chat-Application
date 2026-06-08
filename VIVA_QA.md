# Viva Questions and Answers

1. What is a socket in Java?

   A socket is an endpoint used for communication between two machines or programs over a network.

2. What is the purpose of the `Socket` class?

   The `Socket` class is used by a client to connect to a server and exchange data through input and output streams.

3. What is the purpose of the `ServerSocket` class?

   `ServerSocket` is used by the server to listen for incoming client connection requests on a specific port.

4. What is client-server architecture?

   Client-server architecture is a model where clients request services and a server provides responses or manages communication.

5. Why is multithreading used in this chat application?

   Multithreading allows the server to handle multiple clients at the same time without making one client wait for another.

6. What is a thread?

   A thread is a lightweight unit of execution within a program that can run independently.

7. How does the server handle multiple clients?

   The server accepts each client socket and creates a separate `ClientHandler` thread for that connection.

8. What is TCP/IP?

   TCP/IP is a communication protocol suite used for reliable data transfer over networks.

9. Why is TCP suitable for chat applications?

   TCP ensures reliable, ordered, and error-checked delivery of messages between client and server.

10. What is broadcasting in a chat application?

    Broadcasting means sending one user's message to all connected clients.

11. How are usernames displayed with messages?

    The server stores each client's username and formats messages as `[username] message`.

12. What happens when a client disconnects?

    The server removes that client from the active client list and broadcasts a leave notification.

13. What is the role of `ClientHandler`?

    `ClientHandler` manages communication with one client, including reading messages and sending responses.

14. Why are input and output streams used?

    Streams allow data to be read from and written to socket connections.

15. What is `BufferedReader` used for?

    `BufferedReader` reads text efficiently from the socket or console input stream.

16. What is `PrintWriter` used for?

    `PrintWriter` sends text messages to the socket output stream.

17. Why is exception handling important in networking?

    Network connections can fail unexpectedly, so exception handling prevents crashes and allows graceful cleanup.

18. What port does this project use by default?

    The project uses port `5000` by default.

19. What command disconnects a client?

    The client can type `/exit` to leave the chat gracefully.

20. How can this project be improved?

    It can be improved by adding a GUI, private messaging, user authentication, message history, and encrypted communication.
