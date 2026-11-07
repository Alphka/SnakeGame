# Snake Game

[Português (Brasil)](README.pt-BR.md) | **English**

<p align="center">
	<a href="LICENSE.md">
		<img alt="License: ISC" src="https://img.shields.io/badge/License-ISC-5271FF?style=for-the-badge">
	</a>
</p>

Classic snake game rendered on an HTML canvas, written in plain HTML, CSS and JavaScript, with a sound effect when the snake eats. The game interface is in Brazilian Portuguese.

**Live demo:** <https://alphka.github.io/SnakeGame/>

## Features

- Square board drawn on a `<canvas>`, sized from the browser window (cells of 30 px).
- The snake moves one cell every 100 ms and grows by one segment each time it eats.
- Food appears at a random free cell with a random color.
- Walls are not deadly: the snake wraps around to the opposite edge.
- The game ends when the snake runs into its own body.
- Current score, final score and highest score (the highest score is stored in the browser's `localStorage`).
- Sound effect (`assets/audio.mp3`) played whenever the snake eats.
- "Game over" menu with a button to play again.

## Controls

| Key | Action |
| --- | --- |
| Arrow Up / Down / Left / Right | Change direction (also starts the game) |

The snake cannot reverse directly into itself. The game starts on the first valid arrow key press. There are no touch controls and no pause.

## Tech stack

- HTML5, CSS3 and vanilla JavaScript (ES2022 classes), no dependencies, no build step.
- Canvas 2D API and the `Audio` and `localStorage` browser APIs.
- `script.js` is annotated with JSDoc and `// @ts-check`.

## Requirements

A modern web browser. Node.js, a package manager and a build step are not required.

## Running locally

Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/Alphka/SnakeGame.git
cd SnakeGame
```

You can also serve the folder with any static file server.

## Project structure

```text
.
├── index.html     # Page markup, score and game over menu
├── script.js      # Game logic (Snake, Food and Game classes)
├── style.css      # Styles
└── assets/
    └── audio.mp3  # Sound played when the snake eats
```

## License

[ISC](LICENSE.md) © 2024 Kayo Souza
