# Mini MOBA — Labirinto

Meu primeiro projeto de programação: um jogo de arena estilo MOBA feito em **Python** com **Pygame**, em uma janela de 1200×750.

## Sobre o jogo

Você controla um **atirador** (verde) em um labirinto e luta ao lado de 4 aliados controlados pelo computador contra uma equipe de 5 inimigos. Cada equipe mistura três classes:

- **Guerreiro** — combate corpo a corpo, com muita vida e uma onda de choque como habilidade especial;
- **Atirador** — ataca à distância com projéteis e pode plantar uma mina terrestre;
- **Suporte** — cura os aliados próximos, reflete projéteis e lança um dardo que paralisa o alvo.

Os personagens têm barra de vida, atacam automaticamente o inimigo mais próximo dentro do alcance e desviam das paredes do labirinto. Você vence ao eliminar toda a equipe inimiga; se o seu personagem morrer, é fim de jogo. Ao final, a tela mostra o resultado com opções de reiniciar ou fechar.

## Como rodar

Pré-requisito: Python 3 instalado.

```bash
pip install pygame
python main.py
```

## Controles

- **Segurar o botão do mouse (ou o dedo na tela)** — o personagem se move na direção do cursor;
- **Botão "MINA"** (canto inferior esquerdo) — planta uma mina terrestre na sua posição (com tempo de recarga);
- O ataque é **automático**: basta se aproximar dos inimigos.

## Autor

Samuel Bertachini ([@Samuel1994w](https://github.com/Samuel1994w))
