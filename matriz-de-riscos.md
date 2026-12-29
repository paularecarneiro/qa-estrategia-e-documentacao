# Matriz de riscos — Loja Exemplo (e-commerce fictício)

> Exemplo demonstrativo. A matriz orienta onde concentrar o esforço de teste: risco = probabilidade × impacto. Quanto maior o risco, mais cedo, mais fundo e com mais automação eu testo.

## Escala

- **Probabilidade:** Baixa (1) · Média (2) · Alta (3)
- **Impacto:** Baixo (1) · Médio (2) · Alto (3)
- **Nível de risco:** 1–2 Baixo · 3–4 Médio · 6–9 Alto

## Riscos mapeados

| # | Risco | Prob. | Impacto | Nível | Estratégia de teste |
| --- | --- | --- | --- | --- | --- |
| R-01 | Pagamento aprovado sem pedido criado | 2 | 3 | **6 — Alto** | Testes de integração pedido × pagamento; cenários de falha no meio do fluxo; verificação de consistência dos dados |
| R-02 | Cobrança duplicada (clique repetido, timeout, retry) | 2 | 3 | **6 — Alto** | Testes de idempotência; duplo clique; simulação de lentidão e reenvio |
| R-03 | Regressão em login/carrinho após a entrega | 3 | 3 | **9 — Alto** | Suíte regressiva automatizada dos fluxos críticos a cada build |
| R-04 | Cupom aplicado fora das regras | 2 | 2 | 4 — Médio | Casos de regra de negócio e valores-limite (validade, uso único, valor mínimo) |
| R-05 | Frete calculado incorretamente | 2 | 2 | 4 — Médio | Casos por região/peso; conferência com tabela de frete |
| R-06 | Estoque negativo em compras simultâneas | 1 | 3 | 3 — Médio | Cenário de concorrência; validação da reserva de estoque |
| R-07 | Tagueamento do funil incorreto | 3 | 1 | 3 — Médio | Validação dos eventos em cada etapa do checkout |
| R-08 | Inacessibilidade nas telas novas | 2 | 2 | 4 — Médio | Navegação por teclado, leitor de tela, contraste |
| R-09 | E-mail transacional não enviado | 1 | 2 | 2 — Baixo | Verificação na homologação com caixa de teste |
| R-10 | Lentidão na página de produto | 2 | 1 | 2 — Baixo | Medição de tempo de carregamento nas telas principais |

## Como uso a matriz

1. **Riscos altos** entram primeiro no plano: casos detalhados, automação regressiva e testes de integração.
2. **Riscos médios** recebem casos funcionais dirigidos e sessões exploratórias.
3. **Riscos baixos** são cobertos por verificações pontuais e monitoramento pós-publicação.
4. A matriz é revisada a cada entrega: risco que se materializou vira defeito e caso de regressão; risco novo entra no planejamento da próxima fase.
