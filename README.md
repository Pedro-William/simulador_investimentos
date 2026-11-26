# Simulador de Investimentos em React

## Utilitário de cálculo

A função `calculateInvestmentResults()` está isolada em `src/util/investment.js`. Para cada ano:

- juros do ano = saldo no início do ano × (taxa anual / 100);
- saldo ao fim do ano = saldo anterior + juros do ano + aporte anual.

O aporte é adicionado ao fim de cada ano. A função devolve um array com `year`, `interest`, `valueEndOfYear` e `annualInvestment`. O formatador `formatter` usa `Intl.NumberFormat('en-US')` e mantém os valores em USD, sem casas decimais.

A lógica é pura: não faz fetch, não manipula a interface e não usa estado do React.
