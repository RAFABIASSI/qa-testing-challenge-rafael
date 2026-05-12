# Plano de Testes - API Testing - Restful-Booker

## Objetivo
Validar os principais endpoints da API Restful-Booker, cobrindo autenticação, criação, consulta, atualização e exclusão de reservas.

## Escopo

### Dentro do escopo
- Health check da API
- Autenticação
- Consulta de reservas
- Criação de reserva
- Atualização completa de reserva
- Atualização parcial de reserva
- Exclusão de reserva
- Validação de campos obrigatórios
- Tratamento de erros

### Fora do escopo
- Persistência permanente dos dados
- Integração com sistemas externos
- Testes de carga avançados em larga escala

## Endpoints principais
- GET `/ping`
- POST `/auth`
- GET `/booking`
- GET `/booking/{id}`
- POST `/booking`
- PUT `/booking/{id}`
- PATCH `/booking/{id}`
- DELETE `/booking/{id}`

## Critérios de aceite
- Autenticação deve retornar token válido.
- Criação de reserva deve retornar ID e dados cadastrados.
- Consulta por ID deve retornar os dados da reserva.
- Atualização deve refletir os novos dados.
- Exclusão deve remover ou invalidar o acesso à reserva.
- Campos obrigatórios ausentes devem retornar erro esperado.
- Requests sem autenticação não devem permitir atualização ou exclusão.

## Variáveis de ambiente
- `host`: https://restful-booker.herokuapp.com
- `token`: token gerado no endpoint de autenticação
- `bookingId`: ID da reserva criada durante o teste

## Riscos
- A API pode resetar dados periodicamente.
- IDs fixos podem deixar de existir.
- Dados criados por outros usuários podem interferir nos testes.
- Por ser ambiente público, pode haver instabilidade temporária.
