# Game Parlor

**Fifteen classic games in one box for [Omarchy](https://omarchy.org)'s Game Vibes.** Card tables, desktop classics, board games against the computer, and puzzles, all in one `index.html`, set in a 3D parlor that follows your Omarchy theme.

\<p align="center">   \<a href="[https://omarchy.org](https://omarchy.org)">     \<img src="[https://img.shields.io/badge/Omarchy-Compatible-8B5CF6?style=for-the-badge](https://img.shields.io/badge/Omarchy-Compatible-8B5CF6?style=for-the-badge)" alt="Omarchy Compatible">   \</a>   \<img src="[https://img.shields.io/badge/Game_Vibes-15_Games-22C55E?style=for-the-badge](https://img.shields.io/badge/Game_Vibes-15_Games-22C55E?style=for-the-badge)" alt="15 Games"> \</p>

\<p align="center">   \<a href="[https://github.com/jinzoro/omarchy-game-parlor/stargazers](https://github.com/jinzoro/omarchy-game-parlor/stargazers)">     \<img src="[https://img.shields.io/github/stars/jinzoro/omarchy-game-parlor?style=flat-square&logo=github](https://img.shields.io/github/stars/jinzoro/omarchy-game-parlor?style=flat-square\&logo=github)" alt="GitHub Stars">   \</a>   \<a href="[https://github.com/jinzoro/omarchy-game-parlor/network/members](https://github.com/jinzoro/omarchy-game-parlor/network/members)">     \<img src="[https://img.shields.io/github/forks/jinzoro/omarchy-game-parlor?style=flat-square&logo=github](https://img.shields.io/github/forks/jinzoro/omarchy-game-parlor?style=flat-square\&logo=github)" alt="GitHub Forks">   \</a>   \<a href="[https://github.com/jinzoro/omarchy-game-parlor/issues](https://github.com/jinzoro/omarchy-game-parlor/issues)">     \<img src="[https://img.shields.io/github/issues/jinzoro/omarchy-game-parlor?style=flat-square](https://img.shields.io/github/issues/jinzoro/omarchy-game-parlor?style=flat-square)" alt="GitHub Issues">   \</a>   \<img src="[https://img.shields.io/github/last-commit/jinzoro/omarchy-game-parlor?style=flat-square](https://img.shields.io/github/last-commit/jinzoro/omarchy-game-parlor?style=flat-square)" alt="Last Commit">   \<img src="[https://img.shields.io/github/repo-size/jinzoro/omarchy-game-parlor?style=flat-square](https://img.shields.io/github/repo-size/jinzoro/omarchy-game-parlor?style=flat-square)" alt="Repository Size"> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=flat-square\&logo=html5\&logoColor=white)" alt="HTML5">   \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square\&logo=javascript\&logoColor=black)" alt="JavaScript">   \<img src="[https://img.shields.io/badge/Three.js-black?style=flat-square&logo=threedotjs&logoColor=white](https://img.shields.io/badge/Three.js-black?style=flat-square\&logo=threedotjs\&logoColor=white)" alt="Three.js"> \</p>



![Game Parlor](screenshots/parlor.png)

## Install

From the Omarchy menu: **Install > Gaming > Game Vibes**, then paste this repo's URL:

```
https://github.com/jinzoro/omarchy-game-parlor.git
```

Or from a terminal:

```bash
omarchy games vibes install https://github.com/jinzoro/omarchy-game-parlor.git
```

It installs as `game-parlor` in `~/Games/vibes/` and shows up in Game Vibes in the app launcher. To update, run the same command again.

## What's in the box

![All fifteen games](screenshots/gallery.png)

| | Game | Options |
|---|---|---|
| 🃏 | **Solitaire** (Klondike) | Draw one / three |
| 🃏 | **FreeCell** | — |
| 🕷️ | **Spider** | One / two / four suits |
| 💣 | **Minesweeper** | Beginner 9×9 / Intermediate 16×16 / Expert 30×16 |
| ♥️ | **Hearts**, against three computer players | — |
| 🎯 | **Pinball** | — |
| ♟️ | **Chess**, you play White | Computer: Easy / Medium / Hard |
| ⛀ | **Checkers** | Computer: Easy / Medium / Hard |
| ⚫ | **Reversi** | Computer: Easy / Medium / Hard |
| 🔴 | **Connect Four** | Computer: Easy / Medium / Hard |
| ❌ | **Tic-Tac-Toe** | — |
| 🎲 | **Backgammon** | — |
| 🔢 | **Sudoku** | Easy / Medium / Hard |
| 🟨 | **2048** | — |
| 🐍 | **Snake** | — |

Best scores and win/loss records are saved per game, and per option where it matters (your fastest Expert Minesweeper is kept apart from Beginner).

## Controls

### Everywhere

| Key | Action |
|---|---|
| Arrows / mouse | Pick a game in the parlor |
| 1 – 3 | Choose the game's option (difficulty, draw, suits, board size) |
| Space / Enter | Play |
| Esc / P | Pause |
| B | Back to the game menu (while paused) |
| Q | Back to Game Vibes (while paused) |
| U | Undo (where the game allows it) |
| N | New game / new deal |
| M | Mute |
| ? | Show this game's controls |

Every game plays with either the mouse or the keyboard alone.

## The games

### Solitaire
![Solitaire](screenshots/solitaire.png)

Klondike. Build four suits up from Ace to King, and stack the tableau down in alternating colours.
**Mouse:** drag cards, or click to send them where they fit. **Keys:** arrows move the cursor, Space picks up / puts down / deals from the stock, Enter sends a card where it fits, U undoes.

### FreeCell
![FreeCell](screenshots/freecell.png)

Every card is face up from the start. Use the four free cells to sort the deck onto the foundations. Same controls as Solitaire.

### Spider
![Spider](screenshots/spider.png)

Two decks, ten columns. Build full King-to-Ace runs of one suit to clear them off the table. Play with one, two or four suits. Same controls as Solitaire.

### Minesweeper
![Minesweeper](screenshots/minesweeper.png)

Open every square that isn't a mine. Numbers count the mines touching a square. Your first click is always safe.
**Left click / Space** opens a square (on a number, opens around it), **right click / F** flags a mine, and **arrows** move the cursor.

### Hearts
![Hearts](screenshots/hearts.png)

Four-player trick taking against three computer players. Dodge the hearts and the Queen of Spades. When someone reaches 100, the lowest score wins.
**Click** a card to pass or play it, or use **← →** to move along your hand and **Space / ↑** to choose. **Enter** passes the three chosen cards.

### Pinball
![Pinball](screenshots/pinball.png)

Three balls, two flippers. Light the top lanes to raise the multiplier, and knock down the targets for bonuses.
**← / Z / A** is the left flipper and **→ / / / D** the right. **Hold Space** to pull the plunger and release it to launch. The mouse buttons work the flippers too.

### Chess
![Chess](screenshots/chess.png)

You play White against the computer, with castling, en passant and promotion.
**Click** a piece, then click where it goes, or use **arrows + Space**. **U** takes back your last move.

### Checkers
![Checkers](screenshots/checkers.png)

Jump every enemy piece, or leave it with no move. Captures are compulsory, and reaching the far row crowns a king.
**Click** a piece, then where it lands, or use **arrows + Space**.

### Reversi
![Reversi](screenshots/reversi.png)

Place a disc to trap a line of the computer's discs and flip them. Whoever has the most discs when the board fills wins.
**Click** a marked square, or use **arrows + Space**.

### Connect Four
![Connect Four](screenshots/connect-four.png)

Drop discs into the columns. The first to get four in a row, across, down or diagonally, wins.
**Click** a column, or choose one with **← →** and drop with **Space / ↓**.

### Tic-Tac-Toe
![Tic-Tac-Toe](screenshots/tic-tac-toe.png)

Three in a row. The computer plays perfectly, so it never loses. Can you hold it to a draw?
**Click** a square, or use **arrows + Space**.

### Backgammon
![Backgammon](screenshots/backgammon.png)

Race all fifteen of your checkers home and off the board before the computer does. Hit lone checkers to send them back.
**Space** or clicking the dice rolls. **Click** a checker, then where it goes, or use **← →** to cycle choices and **Space** to pick and move. **X** drops the picked checker and **U** undoes this turn.

### Sudoku
![Sudoku](screenshots/sudoku.png)

Fill the grid so every row, column and 3×3 box holds 1 to 9 exactly once. Every puzzle has exactly one answer.
**Click / arrows** choose a cell, **1–9** write a number, **0 / Backspace** clears it, **E** turns pencil marks on and off, and **H** gives a hint (adds 30 seconds).

### 2048
![2048](screenshots/2048.png)

Slide the tiles, and equal numbers merge into their sum. Reach 2048, then keep going.
**Arrows / WASD** or **dragging** slide every tile, and **U** undoes one move.

### Snake
![Snake](screenshots/snake.png)

Eat the apples and grow. Golden apples are worth five but vanish fast. Don't hit the walls or yourself.
**Arrows / WASD** turn.

## Notes

- Everything is in a single `index.html` with an `icon.svg`. It runs offline and needs nothing from the internet.
- The parlor uses three.js, which Game Vibes provides as `../three.min.js`.
- Colours follow your current Omarchy theme, light or dark.
- To uninstall, delete `~/Games/vibes/game-parlor`.
