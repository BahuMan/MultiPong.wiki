Welcome to the MultiPong wiki!

Link to [data structures](Data-Structures)


typical message exchange:

1. client connects to websocket server
2. client sends [JoinRequest](JoinRequest)
3. server broadcasts [PlayerJoined](PlayerJoined)
4. server sends [SetupBoard](SetupBoard)
5. server sends 0 or more [BallUpdate](BallUpdate)
6. clients send 0 or more [PlayerMove](PlayerMove) -- should be ignored by other clients
6. server sends 0 or more [PlayerUpdate](PlayerUpdate)