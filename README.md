# Teste Prático QA Testing

## Objetivo
Este projeto documenta a validação de duas aplicações:

- **UI Testing:** Sauce Demo
- **API Testing:** Restful-Booker

O objetivo é cobrir os requisitos obrigatórios do teste prático, demonstrando organização, pensamento crítico, análise de riscos, documentação de cenários e evidências.

---

## Aplicações testadas

### Sauce Demo
URL: https://www.saucedemo.com/

Usuários utilizados:
- standard_user
- locked_out_user
- problem_user
- performance_glitch_user
- error_user
- visual_user

Senha:
- secret_sauce

### Restful-Booker
URL base:
- https://restful-booker.herokuapp.com

Credenciais para autenticação:
- username: admin
- password: password123

---

## Estrutura do projeto

```bash
qa-testing-challenge/
├── README.md
├── docs/
│   ├── ui-test-plan.md
│   ├── ui-test-cases.md
│   ├── api-test-plan.md
│   ├── api-test-cases.md
│   ├── bugs.md
│   ├── risks-and-improvements.md
│   └── evidences.md
└── postman/
    ├── Restful-Booker.postman_collection.json
    └── Restful-Booker.postman_environment.json
```

---

## Ferramentas utilizadas

- Navegador Google Chrome
- Postman
- Markdown
- Capturas de tela para evidências
- GitHub para hospedagem do projeto

---

## Premissas assumidas

- O Sauce Demo é uma aplicação pública de demonstração, podendo apresentar comportamentos específicos por tipo de usuário.
- A API Restful-Booker é uma API pública de testes e pode resetar dados periodicamente.
- As evidências devem ser adicionadas na pasta `/evidences` ou vinculadas diretamente na documentação.
- O foco principal foi garantir a cobertura do Nível 1 obrigatório, incluindo alguns pontos diferenciais do Nível 2.

---

## Como executar os testes de API

1. Importar a collection `Restful-Booker.postman_collection.json` no Postman.
2. Importar o environment `Restful-Booker.postman_environment.json`.
3. Selecionar o environment `Restful Booker - QA`.
4. Executar primeiro o request **Auth - Create Token**.
5. Executar os requests de CRUD de reserva.
6. Validar status code, contrato da resposta e mensagens de erro.

---

## Como executar os testes de UI

1. Acessar `https://www.saucedemo.com/`.
2. Executar os cenários descritos em `docs/ui-test-cases.md`.
3. Registrar evidências dos principais fluxos:
   - Login
   - Listagem de produtos
   - Ordenação
   - Carrinho
   - Checkout
   - Logout
4. Registrar bugs e melhorias encontradas.

---

## Resumo da cobertura

### UI Testing
- Login com diferentes usuários
- Ordenação e filtragem de produtos
- Fluxo completo de compra
- Remoção de itens do carrinho
- Navegação entre páginas
- Logout
- Sugestões para responsividade, acessibilidade e automação

### API Testing
- Autenticação
- CRUD de reservas
- Validação de campos obrigatórios
- Filtros e buscas
- Tratamento de erros
- Sugestões de performance, segurança e automação

---

## Observações finais

Os testes foram estruturados com foco em clareza, rastreabilidade e cobertura dos requisitos obrigatórios.  
Para evolução do projeto, recomenda-se incluir automação com Cypress/Playwright para UI e Newman para execução automatizada da collection Postman.
