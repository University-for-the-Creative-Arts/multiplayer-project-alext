# Technical Commentary – Multiplayer Micro-Game 

I built a simple two player obstacle course in Unreal using replication. The game is a small obstacle-course race in which two players run through a level, avoid moving hazards, and try to reach the finish line first. The first player entering the finish line trigger is declared the winner.


#See Demo Link
https://youtu.be/7qU8aNwQVAA
---

## Networking Implementation

The game uses Unreal Engine’s client–server model. The host runs the game as a **Listen Server**, providing full server authority while still allowing the host player to participate. A second instance connects as a **Client**. 

Networking behaviour through replication:

- **GameMode** runs only on the server and decides the game rules, including determining the winner.
- **PlayerController** handles local input and controls the replicated Character.
- **Character** contains replicated variables such as Health and provides RPCs for updating them.
- **Widgets/UI** remain client-only but update in response to replicated values.

Variables affecting gameplay (e.g., Health) use **Replicated** or **RepNotify** so all players see consistent values. RPCs are used where appropriate:

- **Run on Server** – for applying damage and triggering the finish line event.
---

## Replicated Game Features

The project includes the following replicated features required by the brief:

- **Replicated player movement** via Unreal’s CharacterMovement Component.
- **Replicated hazards/obstacles** so players see the same behaviour.
- **Replicated Health system** displayed via a floating UI widget above each player.
- **A complete micro-game loop**: start → run → avoid obstacles → finish → win/lose.

The finish line trigger calls a server RPC that identifies the winning player. The server then updates the game state and instructs each client to display the appropriate UI.

---

## Telemetry and Network Statistics

Network performance was captured using stat net.

This was recorded for both **server** and **client** during a full gameplay run. Key values:

### Server Highlights
- In Rate: ~10,576 bytes/sec  
- Out Rate: ~2,076 bytes/sec  
- Net tick cost: ~0.27–0.40 ms  
- 36 Actor Channels  
- 248 Network Actors tracked  

### Client Highlights
- In Rate: ~7,265 bytes/sec  
- Out Rate: ~705 bytes/sec  
- Net tick cost: ~0.30–0.40 ms  

The results show stable replication, no packet loss.

---

## Playtesting

Testing was performed using a two-window PIE setup simulating a local network. The game was repeatedly run as both server and client to verify:

- correct replication of movement and health  
- correct obstacle behaviour  
- correct finish-line logic  
- correct win/lose UI behaviour  


---
