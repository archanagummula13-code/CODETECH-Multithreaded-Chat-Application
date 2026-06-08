# Sample Output

## Server Console

```text
Chat server started on port 5000.
Waiting for clients...
Alice connected from /127.0.0.1. Active clients: 1
Bob connected from /127.0.0.1. Active clients: 2
Charlie connected from /127.0.0.1. Active clients: 3
Bob disconnected. Active clients: 2
Alice disconnected. Active clients: 1
Charlie disconnected. Active clients: 0
```

## Client 1 Console

```text
Connected to chat server at localhost:5000.
Enter your username:
Alice
Welcome, Alice! Type /exit to leave the chat.
[SERVER] Alice joined the chat.
[SERVER] Bob joined the chat.
[Bob] Hi Alice!
[Alice] Hello Bob, welcome to the chat.
[SERVER] Charlie joined the chat.
[Charlie] Good morning everyone.
[Bob] I am testing the multithreaded chat application.
[SERVER] Bob left the chat.
/exit
Disconnected from chat server.
```

## Client 2 Console

```text
Connected to chat server at localhost:5000.
Enter your username:
Bob
Welcome, Bob! Type /exit to leave the chat.
[SERVER] Bob joined the chat.
[Bob] Hi Alice!
[Alice] Hello Bob, welcome to the chat.
[SERVER] Charlie joined the chat.
[Charlie] Good morning everyone.
[Bob] I am testing the multithreaded chat application.
/exit
Disconnected from chat server.
```

## Client 3 Console

```text
Connected to chat server at localhost:5000.
Enter your username:
Charlie
Welcome, Charlie! Type /exit to leave the chat.
[SERVER] Charlie joined the chat.
[Charlie] Good morning everyone.
[Bob] I am testing the multithreaded chat application.
[SERVER] Bob left the chat.
[SERVER] Alice left the chat.
/exit
Disconnected from chat server.
```
