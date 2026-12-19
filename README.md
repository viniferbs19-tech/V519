<p align="center">
  <img src="assets/cover.png" alt="VS19" width="320">
</p>

<h1 align="center">VS19</h1>

<p align="center">
  Um contador de sequência em tela preta, com orbes que acendem a cada dia vencido.
</p>

---

## O que é

App de uma página só (HTML, CSS e JavaScript puros, sem dependências) para acompanhar uma sequência de dias e manter a disciplina.

- **Orbes:** começa com uma orbe quase apagada que vai acendendo durante o dia. Cada dia concluído deixa uma orbe fixa e acende outra. Elas ficam espalhadas, dançando de leve, até formar um círculo.
- **Relógio:** mostra quanto falta para concluir o dia atual.
- **Dias e data de início:** em display vermelho de segmentos quadrados.
- **Metas:** 1, 7, 15, 30, 60, 90 e 365 dias.
- **Iniciar / Recomeçar:** o botão muda depois de iniciado.
- **Definir começo:** permite informar a data e a hora em que a sequência começou.
- **Recaída:** com até 10 dias, perde metade das orbes. Acima de 10 dias, zera tudo. O recorde pessoal é sempre guardado.

## Como usar

Abra o arquivo `index.html` no navegador. No celular, adicione à tela inicial para usar como app.

Para publicar online com o GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.

## Privacidade

Tudo fica salvo apenas no navegador do próprio aparelho (`localStorage`). Nada é enviado para servidor nenhum. Limpar os dados do site apaga o progresso.

## Personalizar

No topo do script de `index.html`:

```js
const GOALS = [1, 7, 15, 30, 60, 90, 365]; // metas
const RESET_ABOVE = 10;                    // acima disso, recomeçar zera tudo
const MAX_ORBS = 120;                      // orbes no círculo cheio
```
