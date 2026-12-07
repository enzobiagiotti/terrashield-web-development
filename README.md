# TerraShield · Web Development

Página do **TerraShield** feita para a disciplina de Web Development da FIAP (Global Solution 2026). O TerraShield é um sistema de monitoramento de queimadas, enchentes e deslizamentos com dados de satélite.

> A versão principal do projeto está em [terrashield-frontend](https://github.com/enzobiagiotti/terrashield-frontend).

## O que tem na página

- **Slideshow** com os três tipos de desastre, troca automática a cada 4 segundos, botões de anterior/próximo e indicadores clicáveis
- **Troca de tema** (Padrão, Noite e Alerta), feita trocando variáveis CSS pelo JavaScript
- **Formulário de contato com validação** e mensagem de erro em cada campo
- **Quiz** sobre o TerraShield (propósito, edge computing, fontes de dados), com pontuação, progresso e botão de reiniciar

## Como rodar

Não precisa instalar nada. Abra o `index.html` no navegador ou use a extensão Live Server do VS Code.

## Estrutura

```
├── index.html
├── script.js      # slideshow, tema, formulário e quiz
├── css/
│   ├── reset.css
│   └── style.css
└── img/
    └── logo.svg
```

## Equipe

| Nome | Parte |
|---|---|
| Enzo Biagiotti | Slideshow, troca de tema e formulário |
| Vitor Assis | Quiz |

## Stack

HTML, CSS e JavaScript puro, sem framework.
