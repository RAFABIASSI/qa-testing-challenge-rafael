# Casos de Teste - UI Testing - Sauce Demo

| ID | Cenário | Pré-condição | Passos | Resultado esperado | Status |
|---|---|---|---|---|---|
| UI-001 | Login com usuário válido | Estar na tela de login | Informar `standard_user` e `secret_sauce`; clicar em Login | Usuário deve ser direcionado para `/inventory.html` | Pendente |
| UI-002 | Login com usuário bloqueado | Estar na tela de login | Informar `locked_out_user` e `secret_sauce`; clicar em Login | Sistema deve exibir mensagem de usuário bloqueado | Pendente |
| UI-003 | Login com senha inválida | Estar na tela de login | Informar usuário válido e senha inválida | Sistema deve exibir mensagem de erro | Pendente |
| UI-004 | Ordenar produtos por nome A-Z | Usuário logado | Selecionar ordenação Name A to Z | Produtos devem ser exibidos em ordem alfabética crescente | Pendente |
| UI-005 | Ordenar produtos por nome Z-A | Usuário logado | Selecionar ordenação Name Z to A | Produtos devem ser exibidos em ordem alfabética decrescente | Pendente |
| UI-006 | Ordenar produtos por preço menor-maior | Usuário logado | Selecionar Price low to high | Produtos devem ser exibidos do menor para o maior preço | Pendente |
| UI-007 | Ordenar produtos por preço maior-menor | Usuário logado | Selecionar Price high to low | Produtos devem ser exibidos do maior para o menor preço | Pendente |
| UI-008 | Adicionar produto ao carrinho | Usuário logado | Clicar em Add to cart em um produto | Contador do carrinho deve ser atualizado | Pendente |
| UI-009 | Remover produto do carrinho pela listagem | Produto adicionado | Clicar em Remove | Produto deve ser removido e contador atualizado | Pendente |
| UI-010 | Remover produto dentro do carrinho | Produto no carrinho | Acessar carrinho e clicar em Remove | Produto não deve aparecer mais no carrinho | Pendente |
| UI-011 | Navegar para detalhe do produto | Usuário logado | Clicar no nome ou imagem de um produto | Tela de detalhe do produto deve ser exibida | Pendente |
| UI-012 | Retornar da tela de detalhe | Estar no detalhe do produto | Clicar em Back to products | Usuário deve retornar para listagem | Pendente |
| UI-013 | Fluxo completo de compra | Produto no carrinho | Acessar carrinho; Checkout; preencher dados; finalizar | Sistema deve exibir mensagem de compra concluída | Pendente |
| UI-014 | Checkout com campos obrigatórios vazios | Estar no checkout | Clicar em Continue sem preencher campos | Sistema deve exibir erro de campo obrigatório | Pendente |
| UI-015 | Logout | Usuário logado | Abrir menu lateral e clicar em Logout | Usuário deve voltar para tela de login | Pendente |
| UI-016 | Responsividade mobile | Aplicação aberta em tela mobile | Validar login, carrinho e checkout em resolução mobile | Layout deve manter usabilidade sem quebra crítica | Pendente |
| UI-017 | Acessibilidade básica | Aplicação aberta | Validar contraste, foco via teclado e labels dos campos principais | Usuário deve conseguir navegar e identificar elementos principais | Pendente |

## Observações QA
- O usuário `problem_user` pode apresentar comportamentos visuais ou funcionais inconsistentes, sendo útil para análise exploratória.
- O usuário `performance_glitch_user` deve ser utilizado para avaliar lentidão e estabilidade do fluxo.
- O fluxo de checkout deve ser priorizado por ser o principal caminho crítico do e-commerce.
