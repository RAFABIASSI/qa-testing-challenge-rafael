# Análise de Riscos e Sugestões de Melhorias

## Riscos - UI Testing

| Risco | Impacto | Mitigação |
|---|---|---|
| Login indisponível | Usuário não acessa a aplicação | Validar mensagens de erro e logs |
| Ordenação incorreta | Usuário pode tomar decisão errada de compra | Validar todos os tipos de ordenação |
| Carrinho inconsistente | Compra pode ser finalizada com itens incorretos | Validar adição, remoção e persistência |
| Checkout com falha | Interrompe o fluxo principal do e-commerce | Priorizar testes de ponta a ponta |
| Layout quebrado no mobile | Perda de usabilidade | Executar testes responsivos |
| Falta de acessibilidade | Usuários com deficiência podem ser impactados | Validar foco, contraste e labels |

## Riscos - API Testing

| Risco | Impacto | Mitigação |
|---|---|---|
| Falha na autenticação | Operações protegidas não funcionam | Validar token e credenciais |
| API aceita dados inválidos | Base pode ficar inconsistente | Testar campos obrigatórios e tipos inválidos |
| Exclusão sem autorização | Risco de segurança | Validar requests sem token |
| Instabilidade por ambiente público | Testes podem falhar sem bug real | Registrar data/hora e repetir validação |
| Dependência de ID fixo | Teste pode quebrar após reset | Criar dados dinamicamente |

## Sugestões de melhorias

### UI
- Exibir mensagens de erro mais claras em login e checkout.
- Melhorar acessibilidade dos campos e botões principais.
- Garantir responsividade em resoluções mobile.
- Adicionar feedback visual ao adicionar/remover produtos do carrinho.
- Criar testes automatizados dos fluxos críticos.

### API
- Padronizar mensagens de erro.
- Reforçar validação de campos obrigatórios.
- Validar formato de datas.
- Retornar status codes mais consistentes.
- Incluir documentação clara para erros esperados.
- Executar collection via Newman em pipeline CI/CD.
