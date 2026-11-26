# Simulador de Investimentos em React

Aplicação didática de cálculo de investimentos desenvolvida em React com Vite, seguindo o roteiro da Aula 09.

## Como executar

```bash
npm install
npm run dev
```

Abra o endereço exibido pelo Vite no navegador.

Para gerar a versão de produção:

```bash
npm run build
```

## Comportamento esperado

A tela apresenta o logotipo, o título **Investment Calculator**, quatro campos numéricos controlados pelo React e uma tabela anual reativa:

- **Initial Investment** — investimento inicial (padrão: `10000`);
- **Annual Investment** — aporte anual adicionado ao fim de cada ano (padrão: `1200`);
- **Expected Return** — taxa anual esperada em porcentagem (padrão: `6`);
- **Duration** — quantidade de anos simulados (padrão: `10`).

Ao alterar qualquer campo, os resultados são recalculados automaticamente. A tabela mostra, para cada ano, valor acumulado, juros do ano, juros totais e capital investido, formatados em USD conforme o utilitário original do exercício.

Quando a duração é menor que `1`, a tabela é ocultada e uma orientação é exibida ao usuário.

Os valores são ilustrativos: a simulação usa taxa constante, não considera impostos, taxas, inflação ou previsões de retorno e não oferece recomendações financeiras.

## Estrutura

```text
src/
├── assets/investment-calculator-logo.png
├── components/
│   ├── Header.jsx
│   ├── UserInput.jsx
│   └── Results.jsx
├── util/investment.js
├── App.jsx
├── main.jsx
└── index.css
```

O estado dos quatro campos fica no `App` (lifting state up) e é compartilhado com `UserInput` e `Results` por props. A função pura `calculateInvestmentResults()` permanece isolada em `src/util/investment.js`.
