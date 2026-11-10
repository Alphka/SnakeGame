# Snake Game

[English](README.md) | **Português (Brasil)**

<p align="center">
	<a href="LICENSE.md">
		<img alt="Licença" src="https://img.shields.io/badge/Licen%C3%A7a-ISC-5271FF?style=for-the-badge">
	</a>
	<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
	<img alt="HTML5" src="https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white">
	<img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white">
	<a href="https://alphka.github.io/SnakeGame/">
		<img alt="GitHub Pages" src="https://img.shields.io/badge/Deployed%20on-GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white">
	</a>
</p>

Jogo da cobrinha clássico renderizado em um canvas HTML, escrito apenas com HTML, CSS e JavaScript, com um efeito sonoro quando a cobra come. A interface do jogo está em português do Brasil.

**Demonstração online:** <https://alphka.github.io/SnakeGame/>

## Funcionalidades

- Tabuleiro quadrado desenhado em um `<canvas>`, com tamanho calculado a partir da janela do navegador (células de 30 px).
- A cobra anda uma célula a cada 100 ms e cresce um segmento a cada comida.
- A comida surge em uma célula livre aleatória, com cor aleatória.
- A cobra reaparece na borda oposta ao chegar em uma parede.
- O jogo termina quando a cobra bate no próprio corpo.
- Pontuação atual, pontuação final e maior pontuação (a maior pontuação fica salva no `localStorage` do navegador).
- Efeito sonoro (`assets/audio.mp3`) sempre que a cobra come.
- Menu de "Game over" com botão para jogar novamente.

## Controles

| Tecla | Ação |
| --- | --- |
| Setas para cima / baixo / esquerda / direita | Muda a direção (e inicia o jogo) |

## Tecnologias

- HTML5, CSS3 e JavaScript puro (classes ES2022).
- API Canvas 2D e as APIs `Audio` e `localStorage` do navegador.
- `script.js` é anotado com JSDoc e `// @ts-check`.

## Executando localmente

Clone o repositório e abra o `index.html` no navegador:

```bash
git clone https://github.com/Alphka/SnakeGame.git
cd SnakeGame
```

Também é possível servir a pasta com qualquer servidor de arquivos estáticos.

## Estrutura do projeto

```text
.
├── index.html     # Marcação da página, pontuação e menu de game over
├── script.js      # Lógica do jogo (classes Snake, Food e Game)
├── style.css      # Estilos
└── assets/
    └── audio.mp3  # Som tocado quando a cobra come
```

## Licença

[ISC](LICENSE.md) © 2024 Kayo Souza
