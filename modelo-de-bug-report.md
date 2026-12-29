# Modelo de bug report

Um bom registro de defeito permite que qualquer pessoa do time reproduza o problema sem precisar perguntar nada. Este é o modelo que uso, seguido de um exemplo preenchido (fictício).

## Template

```markdown
**Título:** [Área] Resumo curto e específico do problema

**Severidade:** Crítica | Alta | Média | Baixa
**Prioridade:** Alta | Média | Baixa
**Ambiente:** Homologação/Produção · build/versão · navegador/dispositivo
**Caso de teste relacionado:** CT-XXX (se houver)

**Pré-condições:**
- ...

**Passos para reproduzir:**
1. ...
2. ...
3. ...

**Resultado obtido:**
O que aconteceu de fato.

**Resultado esperado:**
O que deveria acontecer, com referência à regra/critério de aceite.

**Evidências:**
- captura de tela/vídeo;
- logs, requisições e respostas relevantes;
- dados de teste utilizados.

**Impacto:**
Quem é afetado, com que frequência e qual o prejuízo para o negócio/usuário.
```

## Exemplo preenchido (fictício)

**Título:** [Checkout] Pagamento aprovado gera dois pedidos ao clicar duas vezes em "Pagar"

**Severidade:** Alta
**Prioridade:** Alta
**Ambiente:** Homologação · build 2.4.1 · Chrome (desktop)
**Caso de teste relacionado:** CT-CHECKOUT-01

**Pré-condições:**
- Usuário de teste logado;
- carrinho com 1 item em estoque;
- cartão de teste aprovado.

**Passos para reproduzir:**
1. Acessar o carrinho e clicar em "Finalizar compra";
2. confirmar endereço e frete;
3. preencher o cartão de teste aprovado;
4. clicar duas vezes seguidas no botão "Pagar".

**Resultado obtido:**
São criados dois pedidos idênticos, ambos com status "Pagamento aprovado", e o estoque do item é baixado duas vezes.

**Resultado esperado:**
Apenas um pedido deve ser criado. O botão "Pagar" deve ser desabilitado após o primeiro clique e a operação deve ser idempotente (critério de aceite REQ-PAG-03).

**Evidências:**
- vídeo da reprodução anexado;
- números dos dois pedidos gerados na mesma sessão;
- requisições de pagamento duplicadas registradas no log da API.

**Impacto:**
Cliente pode ser cobrado em duplicidade e o estoque fica inconsistente. Risco alto em horário de pico, quando a resposta do pagamento demora e o usuário tende a clicar novamente.

## Severidade — como classifico

| Severidade | Critério | Exemplo |
| --- | --- | --- |
| Crítica | Impede o uso ou causa prejuízo direto | checkout fora do ar, cobrança duplicada |
| Alta | Fluxo importante quebrado, sem contorno | cupom válido sempre rejeitado |
| Média | Fluxo funciona com contorno ou impacto parcial | mensagem de erro confusa, mas compra conclui |
| Baixa | Cosmético ou de baixo impacto | desalinhamento visual, texto com erro de digitação |
