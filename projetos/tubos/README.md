# Magic Sort — quebra-cabeça de tubos

Atividade da UFJF em React e TypeScript. O objetivo é separar as bolas por cor usando os tubos vazios para reorganizar o tabuleiro.

## Como jogar

1. Clique em um tubo para selecionar a bola do topo.
2. Clique no tubo de destino. Ele precisa ter espaço e estar vazio ou ter uma bola da mesma cor no topo.
3. Repita até que cada tubo esteja vazio ou cheio de bolas de uma única cor.

Cada jogada válida soma um movimento. Use **Reiniciar Jogo** para voltar ao tabuleiro inicial.

## Como funciona

O [reducer](https://github.com/ufjf-dcc207/ufjf-dcc207-2026-3-a-atv10-thiagodutra06/blob/main/src/context/gameReducer.ts) valida as jogadas e verifica a vitória. O [Context](https://github.com/ufjf-dcc207/ufjf-dcc207-2026-3-a-atv10-thiagodutra06/blob/main/src/context/GameContext.tsx) compartilha o estado com a interface.

## Como executar

A interface e as regras estão em `src/`. Os arquivos `src/package.json` e `src/main.tsx` estão vazios. Para abrir o jogo no navegador, ainda é preciso completar a configuração e o ponto de entrada do projeto React.

[Ver código do projeto](https://github.com/ufjf-dcc207/ufjf-dcc207-2026-3-a-atv10-thiagodutra06)
