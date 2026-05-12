# Plano de Testes - UI Testing - Sauce Demo

## Objetivo
Validar os principais fluxos funcionais da plataforma Sauce Demo, garantindo que o usuário consiga acessar o sistema, navegar pelos produtos, manipular o carrinho, concluir uma compra e realizar logout.

## Escopo

### Dentro do escopo
- Login com diferentes usuários
- Validação de mensagens de erro
- Ordenação de produtos
- Adição e remoção de produtos no carrinho
- Navegação entre páginas
- Fluxo completo de checkout
- Logout

### Fora do escopo
- Integração real com pagamento
- Validação de estoque real
- Integração com serviços externos
- Testes em produção real com dados sensíveis

## Tipos de teste
- Teste funcional
- Teste exploratório
- Teste regressivo
- Teste de usabilidade
- Teste negativo
- Teste de responsividade como diferencial
- Teste de acessibilidade como diferencial

## Massa de teste

| Usuário | Senha | Objetivo |
|---|---|---|
| standard_user | secret_sauce | Validar fluxo positivo |
| locked_out_user | secret_sauce | Validar bloqueio de acesso |
| problem_user | secret_sauce | Validar comportamento inconsistente |
| performance_glitch_user | secret_sauce | Validar lentidão/performance |
| error_user | secret_sauce | Validar cenários com erro |
| visual_user | secret_sauce | Validar inconsistências visuais |

## Critérios de aceite
- Usuário válido deve conseguir acessar a listagem de produtos.
- Usuário bloqueado deve receber mensagem de erro.
- Produtos devem ser ordenados corretamente conforme opção selecionada.
- Itens adicionados devem aparecer corretamente no carrinho.
- Itens removidos não devem permanecer no carrinho.
- Checkout deve ser concluído com sucesso usando dados válidos.
- Logout deve encerrar a sessão e retornar para a tela de login.
