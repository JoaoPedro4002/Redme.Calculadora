# Calculadora de Orçamento Pessoal

## Descrição
Aplicação web simples para registrar despesas e visualizar um resumo mensal. Projeto pessoal — meu primeiro em React — com foco em aplicar conceitos fundamentais de front-end.

## Tecnologias
- React
- JavaScript (ES6+)
- HTML5
- CSS3

## Funcionalidades
- Adicionar despesas (valor, categoria, data, descrição)
- Listagem de despesas registradas
- Resumo mensal com total de despesas por mês
- Interface responsiva e componenteizada

## O que aprendi
- **Gerenciamento de estado:** uso do `useState` para controlar dados reativos da aplicação.  
- **Componentização:** criação e reutilização de componentes (ex.: `Botao`, `Input`, `DespesaCard`).  
- **Props:** passagem de dados e callbacks entre componentes (pai → filho).  
- **Renderização condicional:** exibir telas/elementos conforme estado (formulário aberto/fechado, lista vazia etc.).

## Como executar (local)
1. `git clone <seu-repo-url>`
2. `cd nome-do-projeto`
3. `npm install`
4. `npm start` — abrirá `http://localhost:3000`

## Estrutura sugerida
```
/src
  /components
    Botao.jsx
    Input.jsx
    FormDespesa.jsx
    ListaDespesas.jsx
    ResumoMensal.jsx
  /pages
    Home.jsx
  App.jsx
  index.js
```

## Possíveis melhorias
- Persistência com `localStorage` ou backend (Firebase / Express + DB)
- Filtro por categoria e data
- Gráficos (Recharts / Chart.js) para visualização de gastos
- Validação de formulário e mensagens de erro
- Internacionalização (i18n) / temas (claro/escuro)
