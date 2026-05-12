# Casos de Teste - API Testing - Restful-Booker

| ID | Método | Endpoint | Cenário | Resultado esperado | Status |
|---|---|---|---|---|---|
| API-001 | GET | `/ping` | Validar saúde da API | Status 201 ou resposta indicando API ativa | Pendente |
| API-002 | POST | `/auth` | Gerar token com credenciais válidas | Status 200 e retorno de token | Pendente |
| API-003 | POST | `/auth` | Tentar autenticar com credenciais inválidas | API deve retornar erro ou mensagem de falha | Pendente |
| API-004 | GET | `/booking` | Listar IDs de reservas | Status 200 e lista de IDs | Pendente |
| API-005 | GET | `/booking?firstname=Jim` | Filtrar reserva por nome | Status 200 e lista filtrada | Pendente |
| API-006 | GET | `/booking?checkin=2022-01-01&checkout=2022-01-31` | Filtrar reserva por data | Status 200 e lista filtrada | Pendente |
| API-007 | POST | `/booking` | Criar reserva com payload válido | Status 200 e retorno de `bookingid` | Pendente |
| API-008 | GET | `/booking/{id}` | Consultar reserva criada | Status 200 e dados da reserva | Pendente |
| API-009 | PUT | `/booking/{id}` | Atualizar reserva completa com token | Status 200 e dados atualizados | Pendente |
| API-010 | PATCH | `/booking/{id}` | Atualizar parcialmente uma reserva | Status 200 e campo alterado | Pendente |
| API-011 | DELETE | `/booking/{id}` | Excluir reserva com token | Status 201/200 conforme API e reserva removida | Pendente |
| API-012 | POST | `/booking` | Criar reserva sem firstname | API deve retornar erro ou comportamento deve ser reportado como bug | Pendente |
| API-013 | POST | `/booking` | Criar reserva sem lastname | API deve retornar erro ou comportamento deve ser reportado como bug | Pendente |
| API-014 | POST | `/booking` | Criar reserva sem totalprice | API deve retornar erro ou comportamento deve ser reportado como bug | Pendente |
| API-015 | POST | `/booking` | Criar reserva com datas inválidas | API deve validar formato e regra das datas | Pendente |
| API-016 | PUT | `/booking/{id}` | Atualizar reserva sem autenticação | API deve bloquear alteração | Pendente |
| API-017 | DELETE | `/booking/{id}` | Excluir reserva sem autenticação | API deve bloquear exclusão | Pendente |

## Observações QA
- Os testes negativos são importantes para validar robustez da API.
- Caso a API aceite payload inválido sem retornar erro, isso deve ser registrado como bug ou melhoria.
- Recomenda-se criar uma reserva nova antes dos testes de GET, PUT, PATCH e DELETE para evitar dependência de ID fixo.
