# Mascote virtual

Atividade da UFJF em React e TypeScript. O jogador cuida de um mascote representado por um emoji e acompanha sua saúde, energia, água e comida.

## Como jogar

- **Dar comida** e **Dar água** reabastecem os recursos correspondentes.
- **Ligar/Desligar Luz** recupera energia enquanto o mascote está vivo.
- **Ciclo** avança uma rodada e consome recursos. A falta de recursos pode reduzir a saúde do mascote.

O emoji indica se o mascote está feliz, doente ou morto. O [componente do mascote](https://github.com/ufjf-dcc207/ufjf-dcc207-2026-3-a-atv06-thiagodutra06/blob/main/src/EMOJI.tsx) controla as ações e o [componente de atributo](https://github.com/ufjf-dcc207/ufjf-dcc207-2026-3-a-atv06-thiagodutra06/blob/main/src/Atributo.tsx) exibe os indicadores.

## Como executar

Na raiz do projeto, com Node.js compatível com o Vite, rode:

```sh
npm ci
npm run dev
```

Abra o endereço mostrado pelo Vite no terminal. Em sistemas que diferenciam maiúsculas de minúsculas, ajuste o import em `src/EMOJI.tsx` de `./Emoji.css` para `./EMOJI.css` antes de executar.

[Ver código do projeto](https://github.com/ufjf-dcc207/ufjf-dcc207-2026-3-a-atv06-thiagodutra06)
