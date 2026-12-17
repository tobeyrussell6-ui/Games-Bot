### Discord Gaming Bot

A feature-rich Discord gaming bot featuring 10 popular games, private multiplayer sessions, AI opponents, player statistics and competitive leaderboards.

Features

- 10 fully playable games.
- Player vs Player multiplayer.
- Player vs Bot gameplay.
- Private game sessions.
- Interactive Discord embeds and buttons.
- Individual game interfaces and mechanics.
- Difficulty options where appropriate.
- Persistent player statistics.
- Competitive leaderboards.
- Automatic database creation.
- Statistics saved using SQLite.

Available Games

Game| Description
Chess| Classic strategic chess against players or AI.
Checkers| Traditional checkers with competitive gameplay.
Connect Four| Connect four pieces before your opponent.
Tic-Tac-Toe| Classic three-in-a-row strategy.
UNO| Play the popular card game against others or AI.
Blackjack| Beat the dealer without exceeding 21.
Poker| Compete using poker hands and strategy.
Wordle| Guess the hidden five-letter word.
Sudoku| Complete number puzzles at different difficulties.
Minesweeper| Reveal safe squares without hitting mines.

Slash Commands

"/games"

Opens the interactive game browser, allowing players to select and start games.

"/stats"

Displays personal gaming statistics, including:

- Games played
- Games won
- Games lost
- Draws
- Win percentage
- Favourite game

"/leaderboard"

Displays competitive player rankings based on recorded performance.

Installation

Requirements

- Node.js 20.11.0 or newer
- A Discord application and bot
- A hosting platform that supports Node.js

1. Install dependencies

npm install

2. Configure environment variables

Add these two environment variables to your hosting platform:

Variable| Value
"CLIENT"| Your Discord Application ID
"TOKEN"| Your Discord Bot Token

No additional environment variables are required.

3. Start the bot

npm start

Database

The bot automatically creates its SQLite database.

Database file:

games.sqlite

Player statistics and other persistent information are stored locally.

Technology

- Node.js
- discord.js
- SQLite
- JavaScript

Privacy

Multiplayer games are designed to be private to their participants. Solo games use private interactions, and player statistics are recorded independently.

Project Structure

Gaming-Bot/
├── index.js
├── package.json
├── games.sqlite
└── README.md

Credits

Developed as an independent Discord gaming project.

All games are designed to provide an enjoyable, interactive and replayable experience directly within Discord.
