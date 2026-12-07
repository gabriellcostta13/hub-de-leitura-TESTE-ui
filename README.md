# 🧪 Hub de Leitura — Automação de Testes E2E com Cypress

Projeto de automação de testes de interface com Cypress, cobrindo fluxos End-to-End (E2E) da aplicação **Hub de Leitura** com dados dinâmicos e comandos reutilizáveis.

## 🎯 Objetivo

Automatizar fluxos reais de usuário — cadastro, login, catálogo, busca e contato — com organização de suíte E2E por fluxo, e não apenas testes isolados.

## 🧪 Cenários automatizados — 7 arquivos de spec

| Arquivo | Fluxo |
|---------|-------|
| `cadastro.cy.js` | Cadastro de usuário |
| `login.cy.js` | Login |
| `end-to-end.cy.js` | Fluxo completo de cadastro + login |
| `catalogo.cy.js` | Catálogo de livros |
| `catalogo-buscar.cy.js` | Busca de livros |
| `navegacao-catalogo.cy.js` | Navegação pelo catálogo |
| `contato.cy.js` | Formulário de contato |

## 🤖 Técnicas utilizadas

- Cypress 15
- JavaScript
- Testes E2E e de UI, com assertions nos arquivos de teste
- Faker para geração de dados dinâmicos
- Custom Commands para centralizar ações reutilizáveis (cadastro e login)
- Fixtures (`livros.json`, `usuario.json`)
- Organização de suítes de teste

## 📁 Estrutura

```text
cypress/
├── e2e/
│   ├── cadastro.cy.js
│   ├── catalogo-buscar.cy.js
│   ├── catalogo.cy.js
│   ├── contato.cy.js
│   ├── end-to-end.cy.js
│   ├── login.cy.js
│   └── navegacao-catalogo.cy.js
├── fixtures/
│   ├── livros.json
│   └── usuario.json
└── support/
    ├── commands.js
    └── e2e.js
```

## 🛠️ Tecnologias

- Cypress
- JavaScript
- Faker
- Mocha
- Node.js
- Git / GitHub

## 🚀 Executando o projeto

```bash
npm install
npm test              # cypress run (headless)
npm run cy:open       # interface do Cypress
npm run cy:run:chrome # execução no Chrome
```

> Observação: a aplicação Hub de Leitura precisa estar disponível para os testes E2E rodarem. Se o alvo local/remoto mudar, documentar a URL base aqui antes de publicar este README.

## ✅ Resultados / evidência

> **Preencher após a primeira execução completa (`npm test`).**
>
> - Total de specs / testes: 7 arquivos de spec — contagem de testes individuais [preencher após rodar, não inventar]
> - Resultado: [preencher após rodar]
> - CI: este repositório hoje **não tem** workflow de GitHub Actions. O workflow de Cypress preparado para o Swag Labs (ver `workflows/cypress.yml`) pode ser adaptado para cá trocando apenas o nome do job — ver `SUMMARY.md`.

## 📌 O que este projeto cobre

- Automação de fluxos E2E completos, não só login
- Validação de interface com dados dinâmicos
- Criação de comandos reutilizáveis e uso de fixtures
- Organização de suítes de teste por fluxo

## 👤 Autor

**Gabriel Costa | Analista de QA Júnior**

- [LinkedIn](https://www.linkedin.com/in/gabrielcostatec/)
- [GitHub](https://github.com/gabriellcostta13)
