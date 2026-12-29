# Casos de teste — Loja Exemplo (e-commerce fictício)

> Exemplos demonstrativos com produto fictício. Mostro dois formatos que uso no dia a dia: o caso estruturado, para execução e evidência detalhadas, e o cenário BDD/Gherkin, que também serve como especificação viva e base para automação.

## Formato estruturado

### CT-CHECKOUT-01 — Concluir compra com cartão aprovado

- **Requisito relacionado:** REQ-PAG-01 (pagamento com cartão)
- **Prioridade:** Alta
- **Pré-condições:** usuário logado; carrinho com 1 item em estoque; endereço cadastrado.
- **Dados de teste:** cartão de teste aprovado do provedor de pagamento.
- **Passos:**
  1. Acessar o carrinho e clicar em "Finalizar compra";
  2. confirmar endereço de entrega e opção de frete;
  3. selecionar pagamento com cartão e preencher os dados;
  4. clicar em "Pagar".
- **Resultado esperado:**
  - pagamento aprovado;
  - pedido criado com status "Pagamento aprovado";
  - tela de confirmação com número do pedido;
  - e-mail de confirmação enviado ao usuário.

### CT-CHECKOUT-02 — Cartão recusado não cria pedido pago

- **Requisito relacionado:** REQ-PAG-01
- **Prioridade:** Alta
- **Pré-condições:** usuário logado; carrinho com 1 item em estoque.
- **Dados de teste:** cartão de teste recusado.
- **Passos:**
  1. Iniciar o checkout e preencher endereço e frete;
  2. informar o cartão recusado e clicar em "Pagar".
- **Resultado esperado:**
  - mensagem clara de recusa, sem expor detalhes internos;
  - nenhum pedido com status pago;
  - carrinho preservado para nova tentativa.

### CT-CUPOM-01 — Cupom expirado é rejeitado

- **Requisito relacionado:** REQ-CUP-02 (validade de cupons)
- **Prioridade:** Média
- **Pré-condições:** carrinho com itens; cupom expirado cadastrado.
- **Passos:**
  1. No carrinho, informar o código do cupom expirado;
  2. clicar em "Aplicar".
- **Resultado esperado:**
  - mensagem "Cupom expirado";
  - total do carrinho sem desconto.

## Formato BDD/Gherkin

```gherkin
# language: pt
Funcionalidade: Pagamento do pedido
  Como cliente da loja
  Quero pagar meu pedido com cartão ou Pix
  Para concluir a compra com segurança

  Cenário: Pagamento com cartão aprovado
    Dado que estou logado e meu carrinho tem itens em estoque
    Quando finalizo a compra pagando com cartão válido
    Então o pagamento deve ser aprovado
    E devo ver a confirmação com o número do pedido

  Cenário: Pagamento com Pix expirado
    Dado que gerei um Pix para o meu pedido
    Quando o prazo de pagamento expira sem confirmação
    Então o pedido deve ser cancelado automaticamente
    E os itens devem voltar ao estoque

  Esquema do Cenário: Cupons inválidos não aplicam desconto
    Dado que meu carrinho tem itens
    Quando aplico o cupom "<cupom>"
    Então devo ver a mensagem "<mensagem>"
    E o total deve permanecer sem desconto

    Exemplos:
      | cupom        | mensagem              |
      | EXPIRADO10   | Cupom expirado        |
      | NAOEXISTE    | Cupom não encontrado  |
      | PRIMEIRACOMPRA | Cupom já utilizado  |
```

## Rastreabilidade

Cada caso referencia o requisito de origem e, quando automatizado, o cenário correspondente na suíte. Defeitos encontrados na execução são ligados ao caso que os revelou, fechando o ciclo requisito → caso → execução → defeito → reteste.
