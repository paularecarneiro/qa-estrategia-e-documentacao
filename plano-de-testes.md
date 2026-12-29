# Plano de testes — Loja Exemplo (e-commerce fictício)

> Exemplo demonstrativo com produto fictício. Nenhum dado real de cliente é utilizado.

- **Produto:** Loja Exemplo — e-commerce Web e Mobile
- **Versão:** 1.0
- **Responsável por QA:** Paula Renata Carneiro
- **Contexto:** lançamento da nova área de checkout com pagamento via cartão e Pix

## 1. Objetivo

Garantir que o novo checkout permita concluir compras com segurança e sem fricção, cobrindo os fluxos críticos de negócio e os principais riscos de regressão nas áreas de catálogo, carrinho e conta do usuário.

## 2. Escopo

### Dentro do escopo

- Cadastro, login e recuperação de senha;
- busca, listagem e página de produto;
- carrinho (adicionar, remover, alterar quantidade, cupom de desconto);
- checkout completo: endereço, frete, pagamento com cartão e Pix;
- confirmação do pedido e e-mail transacional;
- área "Meus pedidos" (consulta e status);
- testes de API dos serviços de catálogo, carrinho e pedidos;
- acessibilidade das telas principais e validação de tagueamento dos eventos de funil.

### Fora do escopo

- Painel administrativo interno;
- integrações com transportadoras além do cálculo de frete;
- testes de carga em produção (previstos em janela própria).

## 3. Riscos principais

| Risco | Impacto | Mitigação no plano |
| --- | --- | --- |
| Pagamento aprovado sem pedido criado (ou o inverso) | Alto — prejuízo e reclamação | Testes de integração pedido × pagamento, cenários de falha e reprocessamento |
| Cobrança duplicada em clique repetido ou timeout | Alto | Testes de idempotência e de comportamento em lentidão |
| Cupom aplicado indevidamente | Médio — perda de margem | Casos de regra de negócio e valores-limite |
| Regressão em login e carrinho | Alto — bloqueia a venda | Suíte regressiva automatizada dos fluxos críticos |
| Eventos de funil incorretos | Médio — decisão com dado errado | Validação de tagueamento nas telas do checkout |

A análise completa está em [matriz-de-riscos.md](matriz-de-riscos.md).

## 4. Tipos de teste

- **Funcionais:** regras de negócio de cada fluxo, positivos e negativos;
- **Regressivos:** suíte automatizada dos fluxos críticos a cada entrega;
- **Integração:** APIs de catálogo, carrinho, pedidos e pagamento;
- **Exploratórios:** sessões charter nas áreas novas e de maior risco;
- **Usabilidade e acessibilidade:** navegação por teclado, leitores de tela, contraste;
- **Compatibilidade:** navegadores e dispositivos mais usados pelos clientes;
- **Homologação/UAT:** validação com a área de negócio antes da publicação.

## 5. Critérios de entrada

- Requisitos e critérios de aceite revisados com produto e desenvolvimento;
- ambiente de homologação estável, com massa de dados de teste;
- build identificada e notas da versão disponíveis;
- APIs e integrações acessíveis no ambiente de teste.

## 6. Critérios de saída

- 100% dos casos críticos executados e aprovados;
- nenhum defeito aberto de severidade alta ou crítica;
- defeitos médios conhecidos, registrados e aceitos pela área de negócio;
- suíte regressiva automatizada verde;
- evidências de execução e relatório final publicados para o time.

## 7. Ambientes e dados

| Ambiente | Uso |
| --- | --- |
| Desenvolvimento | testes unitários e de integração do time de desenvolvimento |
| Homologação | testes funcionais, regressivos, exploratórios e UAT |
| Produção | smoke test pós-publicação e monitoramento |

Massa de dados fictícia e controlada: usuários de teste, produtos com/sem estoque, cupons válidos/expirados e cartões de teste do provedor de pagamento. Nenhum dado real de cliente é usado em testes.

## 8. Cronograma por fases

| Fase | Atividades | Responsáveis |
| --- | --- | --- |
| 1. Análise | revisão de requisitos, critérios de aceite, riscos | QA + Produto |
| 2. Planejamento | plano de testes, casos, massa de dados | QA |
| 3. Execução | funcionais, integração, exploratórios, registro de defeitos | QA |
| 4. Regressão | suíte automatizada + regressão manual dos fluxos críticos | QA |
| 5. Homologação | UAT com a área de negócio, ajustes finais | QA + Negócio |
| 6. Publicação | smoke test em produção e acompanhamento | QA + Desenvolvimento |

## 9. Gestão de defeitos

Defeitos registrados na ferramenta do time (Jira), com severidade, prioridade, passos de reprodução e evidências, seguindo o [modelo-de-bug-report.md](modelo-de-bug-report.md). Triagem diária durante a execução; defeitos críticos interrompem a fase até a correção e o reteste.
