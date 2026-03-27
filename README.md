# RevX 

Welcome to RevX, a fast paced cross platform multiplayer car racing game developed using Unreal Engine 5, powered by Chaos Vehicles and the EOS Plugin. Race against your friends in real time across Windows and Android devices in a shared online session.

RevX delivers an exciting competitive racing experience where players can host private lobbies, customize race settings, and compete to claim the top position on the leaderboard.


# Gameplay

In RevX, players compete in a multiplayer race across dynamic tracks. Each race consists of multiple laps, and the goal is simple: finish first.

Players join a shared lobby before the race begins, where the host can configure match settings such as map selection and lap count. Once the race starts, all players compete simultaneously, with real-time updates on lap progression and race position.

The race ends when the first player completes all laps, after which final standings are displayed.


# Features
- Cross-Platform Play : Seamlessly race between Windows and Android players in the same room.
- Multiplayer Lobby System : Create or join private rooms using a unique 5-letter room code.
- Custom Match Settings : Host players can:
  - Select number of laps (3 / 5 / 8)
  - Choose between multiple maps (Map1 / Map2 / Map3)
- Real-Time Player Tracking : Live updates for:
  - Player positions (e.g., 1st / 4)
  - Lap progression (e.g., Lap 2 / 5)
- Dynamic Lobby UI :
  - Displays players joined (e.g., 1/4 up to 4/4)
  - Updates instantly when players join or leave
  - Start button available only to host
- Mini Map System : View track layout and real-time positions of all racers.
- End Game & Leaderboard
  - Race ends when the first player finishes all laps
  - Displays finishing position (1st, 2nd, etc.)
  - Full leaderboard shown after race completion
- EOS Integration : Reliable session management and matchmaking using Epic Online Services.
- Replication System : Smooth multiplayer experience powered by Unreal Engine’s replication framework.


# Running the Game
- Host a Game
  - Select "Host" from the main menu
  - Enter the lobby
  - Configure race settings (laps and map)
  - Share the 5-letter room code with friends
- Join a Game
  - Select "Join" from the menu
  - Enter the room code
  - Join the lobby and wait for the host to start
- Once all players are ready, the host starts the race and all players are transitioned to the race map.


# How to Play
- Join or Host a Lobby : Create a room or join an existing one using a room code.
- Wait in Lobby : Watch player count update as others join (up to 4 players).
- Start the Race : Host starts the match when ready.
- Race to Win :
  - Complete all laps before other players
  - Track your position and lap progress in real time
- Finish Line
  - Race ends when a player completes all laps
  - View your final position
- Leaderboard : After a short delay, see the full race standings with all players ranked.


# Technical Overview
- Engine: Unreal Engine 5
- Networking: Unreal Engine Replication System
- Online Services: EOS Plugin (Epic Online Services)
- Vehicle System: Chaos Vehicles
- Platforms: Windows & Android


# Feedback

We welcome your feedback! If you encounter bugs, have feature requests, or want to improve the game, feel free to open an issue in the repository.

Help us make RevX even faster, smoother, and more competitive 🚗💨
