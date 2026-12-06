# Sprint 5 Report

### Link Degradation Analysis
![link impairments](../../screenshots/link_impairments.png)
![annotated wireshark](../../screenshots/sprint_5_degraded_network.pcap%2012_6_2026%201_52_09%20PM.png)

### Stateful Reconnection
When a user disconnects, there is a grace period that allows for the user reconnect. Server log shows black disconnecting, reconnecting, queueing, and joining the original game. The packet_id is clientbound_game_start, but it contains the state of the game that was left and not a new game state.
```
Closing connection to  ('192.168.10.2', 56788)
User disconnected: black
Accepted connection from:  ('192.168.10.2', 35140)
Received packet: {'packet_id': 'serverbound_queue_game', 'username': 'user 1'}
Sending packet: {'packet_id': 'clientbound_game_start', 'board_state': 'rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 1 2', 'color': 'b', 'opponent_username': 'user 2'}
Received packet: {'packet_id': 'serverbound_turn', 'move': 'e7e5'}
```
If black does not reconnect, the game is concluded.
```
Closing connection to  ('192.168.10.2', 35140)
User disconnected: black
Sending packet: {'packet_id': 'clientbound_game_end', 'winner': 'w', 'win_condition': 'Opponent disconnected', 'board_state': 'rnbqkbnr/pppp1ppp/8/4p3/4P3/8/PPPP1PPP/RNBQKBNR w KQkq e6 2 3'}
```

## Architectural Choices 
### Architectural Model Selection
For this project I decided to use selectors for concurrency. 
The downside is that the selector can only service one connective at a time, but does not wait for I/O events. 
Multithreading would allow for true concurrency, but it is harder to implement as the state must be synchronized on all threads.
With minimal computation and number of connections, selectors worked great.


### Libraries Used

| Library  | Usage Description  |
|---|---|
| sys  | Used for readings command line arguments  |
| json  | For structuring packets  |
| selectors  | For concurency|
| socket  | Network sockets for communication|
| struct  | For encoding and decoding packets |
| typing  | Python type hinting  |
| types  | For formatting data in each selector |
| random  | For assigning white and black players |
| time  | For disconnect timeout to end game |

## Retrospective
### What Went Right
Using selectors was the right choice, it was easy to implement and worked great. 
The protocol worked well with the length prefix encoding and I never had errors reading packets during development and testing.


Using java-style method & variable naming and formating was helpful to me. 
I like detailed descriptive name and types, but Python does not have types and tends to abbreviate names. Also breaking up the sources into more than two files helped with organization, notably [packets.py](../../src/packets.py), which streamlines creation of JSON packets.

#### Formatting code example
```python
def createClientboundEndGame(colorOfWinner : str, winCondition: str, fen : str) -> dict[str, Any]: # type hinting & camel case names
    packet = createBasePacket("clientbound_game_end")
    packet["winner"] = colorOfWinner
    packet["win_condition"] = winCondition
    packet["board_state"] = fen
    return packet

def createBasePacket(packetType : str) -> dict[str, Any]:
    return {"packet_id": packetType}
```

### What Could Be Improved
Some improvements could be made to the structure of each Python source file and structuring on data. I am used to writing object-oriented code, and I strongly dislike OOP in Python, so I wrote this is in a procedural/functional way. There are cleaner ways to structure the data, but what I have works.

The main improvement would be choice of game. Chess is complicated and takes time; 
the time required was fully manageable, but a bit unnecessary. 
Additionally, not using AI increased the time needed, but I feel I have a better understanding of the implementation by handwriting all the code.