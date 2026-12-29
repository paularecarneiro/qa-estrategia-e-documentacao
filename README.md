# QA — Estratégia e Documentação de Testes

Nem só de automação vive a qualidade. Este repositório mostra o lado estratégico do meu trabalho como Analista de QA Sênior: como planejo os testes de um produto, priorizo por risco, documento casos e registro defeitos de forma que o time consiga agir rápido.

Todos os exemplos usam um **e-commerce fictício** ("Loja Exemplo"), criado apenas para demonstração. Nenhum dado real de cliente é utilizado.

## Sobre este projeto

Com mais de 13 anos de QA, aprendi que o maior ganho não está em encontrar defeito no fim, mas em planejar bem no começo: priorizar por risco, rastrear o requisito até o reteste e registrar evidências que qualquer pessoa do time consiga reproduzir.

## Conteúdo

| Documento | O que demonstra |
| --- | --- |
| [plano-de-testes.md](plano-de-testes.md) | Plano completo: escopo, riscos, tipos de teste, critérios de entrada e saída, ambientes e cronograma por fases |
| [casos-de-teste.md](casos-de-teste.md) | Casos em formato estruturado e em BDD/Gherkin, com rastreabilidade |
| [matriz-de-riscos.md](matriz-de-riscos.md) | Priorização por probabilidade × impacto, ligando risco a estratégia de teste |
| [modelo-de-bug-report.md](modelo-de-bug-report.md) | Template de defeito + exemplo preenchido, com evidências e severidade |

## Como trabalho

- **Qualidade desde o início:** participo da análise de requisitos e critérios de aceite antes do desenvolvimento, para prevenir defeitos em vez de apenas encontrá-los.
- **Priorização por risco:** o esforço de teste vai primeiro para o que pode causar maior dano ao negócio e ao usuário.
- **Rastreabilidade:** requisito → cenário → execução → defeito → correção → reteste, sem perder o fio.
- **Evidências claras:** cada execução e cada defeito registrados com passos, dados e resultado, para qualquer pessoa do time reproduzir.
- **Automação onde faz sentido:** fluxos críticos e regressivos automatizados; exploração e julgamento humano onde a automação não alcança.

## Autora

Paula Renata Carneiro — Analista de QA Sênior, CTFL (ISTQB), com experiência em testes de software desde 2012.
LinkedIn: https://www.linkedin.com/in/paula-renata-carneiro/
