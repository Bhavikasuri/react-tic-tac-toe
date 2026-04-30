# Tic Tac Toe

A React-based Tic Tac Toe game built with Create React App. This project demonstrates a classic board game UI, game state management, and clean component structure in React.

## Features

- Interactive 3x3 Tic Tac Toe board
- Player turn tracking (X and O)
- Win detection for rows, columns, and diagonals
- Draw detection when no moves remain
- Simple responsive styling for a polished experience

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm 9 or later

### Install dependencies

```bash
npm install
```

### Run locally

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) to view the app in your browser.

### Build for production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## Project Structure

- `src/` — application source files
- `src/App.js` — main app component
- `src/index.js` — React entry point
- `src/Components/TicTacToe/TicTacToe.jsx` — game board and logic
- `src/Components/TicTacToe/TicTacToe.css` — Tic Tac Toe styles

## How to Play

1. Click an empty square to place your mark.
2. Players alternate between `X` and `O`.
3. The first player to connect three marks in a row wins.
4. If all squares are filled without a winner, the game ends in a draw.

## Learn More

This app was bootstrapped with [Create React App](https://create-react-app.dev/).

Useful links:

- [React documentation](https://reactjs.org/)
- [Create React App documentation](https://create-react-app.dev/docs/getting-started)

## License

This project is open source and free to use.
