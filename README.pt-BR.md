# Jogo da Cobrinha

**Português (Brasil)** | [English](README.md)

<p align="center">
	<a href="LICENSE.md">
		<img alt="Licença: ISC" src="https://img.shields.io/badge/Licen%C3%A7a-ISC-5271FF?style=for-the-badge">
	</a>
</p>

Jogo da cobrinha clássico renderizado em um canvas HTML, escrito apenas com HTML, CSS e JavaScript, com um efeito sonoro quando a cobra come. A interface do jogo está em português do Brasil.

**Demonstração online:** <https://alphka.github.io/SnakeGame/>

## Funcionalidades

- Tabuleiro quadrado desenhado em um `<canvas>`, com tamanho calculado a partir da janela do navegador (células de 30 px).
- A cobra anda uma célula a cada 100 ms e cresce um segmento a cada comida.
- A comida surge em uma célula livre aleatória, com cor aleatória.
- As paredes não matam: a cobra reaparece na borda oposta.
- O jogo termina quando a cobra bate no próprio corpo.
- Pontuação atual, pontuação final e maior pontuação (a maior pontuação fica salva no `localStorage` do navegador).
- Efeito sonoro (`assets/audio.mp3`) sempre que a cobra come.
- Menu de "Game over" com botão para jogar novamente.

## Controles

| Tecla | Ação |
| --- | --- |
| Setas para cima / baixo / esquerda / direita | Muda a direção (e inicia o jogo) |

A cobra não pode inverter diretamente o sentido do movimento. O jogo começa na primeira seta válida pressionada. Não há controles por toque nem pausa.

## Tecnologias

- HTML5, CSS3 e JavaScript puro (classes ES2022), sem dependências e sem etapa de build.
- API Canvas 2D e as APIs `Audio` e `localStorage` do navegador.
- `script.js` é anotado com JSDoc e `// @ts-check`.

## Requisitos

Um navegador moderno. Não são necessários Node.js, gerenciador de pacotes nem build.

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
    └── audio.mp3  # Som reproduzido quando a cobra come
```

## Licença

[ISC](LICENSE.md) © 2024 Kayo Souza
