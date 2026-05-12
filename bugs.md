# Análise de Bugs

## Modelo de bug

### BUG-001 - Título do problema
**Ambiente:**  
**Funcionalidade:**  
**Severidade:**  
**Prioridade:**  
**Pré-condição:**  
**Passos para reproduzir:**  
1.  
2.  
3.  

**Resultado atual:**  
**Resultado esperado:**  
**Evidência:**  
**Observação QA:**  

---

## Possíveis pontos de atenção em UI

### BUG-UI-001 - Usuário bloqueado acessando sistema
**Resultado esperado:** O usuário `locked_out_user` não deve acessar o sistema.  
**Impacto:** Segurança e regra de acesso.  
**Status:** A validar.

### BUG-UI-002 - Ordenação de produtos incorreta
**Resultado esperado:** Produtos devem respeitar a ordenação selecionada.  
**Impacto:** Experiência do usuário e confiabilidade da vitrine.  
**Status:** A validar.

### BUG-UI-003 - Carrinho não atualiza corretamente
**Resultado esperado:** Itens adicionados/removidos devem refletir corretamente no contador e na tela do carrinho.  
**Impacto:** Fluxo crítico de compra.  
**Status:** A validar.

### BUG-UI-004 - Falha no checkout com dados válidos
**Resultado esperado:** Compra deve ser finalizada com sucesso.  
**Impacto:** Fluxo principal do e-commerce.  
**Status:** A validar.

---

## Possíveis pontos de atenção em API

### BUG-API-001 - API aceita criação de reserva sem campo obrigatório
**Resultado esperado:** API deve rejeitar payload sem campos obrigatórios.  
**Impacto:** Integridade dos dados.  
**Status:** A validar.

### BUG-API-002 - Atualização permitida sem autenticação
**Resultado esperado:** PUT/PATCH/DELETE devem exigir autenticação.  
**Impacto:** Segurança.  
**Status:** A validar.

### BUG-API-003 - Datas inválidas aceitas na reserva
**Resultado esperado:** API deve validar formato e coerência das datas.  
**Impacto:** Qualidade e consistência dos dados.  
**Status:** A validar.
