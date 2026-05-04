# Magic & Friends

A multiplayer Commander format card game prototype built with Node.js, React, and Socket.IO.

## Features

- **Commander Format**: 40 life, 100-card singleton decks, color identity restrictions, commander tax
- **Online Multiplayer**: Up to 4 players via WebSockets
- **Real-time Gameplay**: Synchronized game state across all players
- **Card Database**: Uses MTGJSON data for card information

## Commander Rules Implemented

- 40 starting life
- 100-card singleton deck (including commander)
- Color identity deck construction restriction
- Commander starts in command zone
- Commander tax (+2 mana for each previous cast)
- 21 combat damage from a single commander causes loss
- Standard MTG phases: Untap, Upkeep, Draw, Main, Combat, End

## Tech Stack

- **Backend**: Node.js, Express, Socket.IO
- **Frontend**: React, Socket.IO Client
- **Card Data**: MTGJSON API

## Getting Started

### Prerequisites

- Node.js 16+
- npm or yarn

### Installation

1. Install server dependencies:
```bash
cd server
npm install
```

2. Install client dependencies:
```bash
cd client
npm install
```

### Running the Game

1. Start the server:
```bash
cd server
npm run dev
```

2. In a new terminal, start the client:
```bash
cd client
npm start
```

3. Open http://localhost:3000 in your browser

## How to Play

1. **Create or Join a Room**: Enter your name and create a room, or join an existing room with a room code
2. **Select a Commander**: Choose a legendary creature as your commander
3. **Build Your Deck**: Add 99 cards that match your commander's color identity
4. **Start Game**: Host starts the game when all players are ready
5. **Play**: Take turns playing cards, attacking opponents, and using abilities

## Project Structure

```
magic-and-friends/
├── server/
│   ├── src/
│   │   ├── index.js              # Server entry point
│   │   ├── models/
│   │   │   └── CardDatabase.js   # Card data management
│   │   └── game/
│   │       ├── GameRoom.js       # Room management
│   │       └── CommanderGame.js  # Game engine
│   └── package.json
├── client/
│   ├── src/
│   │   ├── App.js                # Main app component
│   │   ├── components/
│   │   │   ├── Lobby.js          # Lobby/room UI
│   │   │   └── GameBoard.js      # Game UI
│   │   └── index.css             # Styles
│   └── package.json
└── README.md
```

## Limitations (Prototype)

This is a simplified prototype with the following limitations:

- Card effects are hardcoded for a sample set of cards
- Full MTG rules engine is not implemented (no stack resolution, priority passes are simplified)
- Deck building uses a limited card pool
- No AI opponents - requires human players
- No persistence between sessions

## Future Enhancements

- Full MTG rules engine with stack and priority system
- Complete card database from MTGJSON
- Comprehensive card effect implementation
- Deck building with full card search
- Game history and replay
- Spectator mode

## License

MIT
