# Gustavo Nascimento

**Analista desenvolvedor | Integração de sistemas, automação e IA aplicada**

Conecto ERPs, lojas virtuais e sistemas internos. Também desenvolvo aplicações sob medida e automatizo tarefas que hoje dependem de planilhas, conferências manuais ou digitação repetida.

**Disponível para projetos freelance** · [Conversar por e-mail](mailto:casadigitalrp@gmail.com) · [LinkedIn](https://www.linkedin.com/in/guga-nascimento) · [CasaDigitalRP](https://github.com/casadigitalrp-create/CasaDigitalRP)

## Integrações em produção

Quando um pedido é pago na loja e não aparece no ERP, por onde começar? Eu acompanho o caminho do pedido, da resposta da API ao registro no banco. Em uma migração, encontrei a causa no mapeamento da forma de pagamento. Ajustei a correspondência entre os sistemas e conferi a entrada do primeiro pedido no ERP.

| Desafio | Como trabalhei |
| :--- | :--- |
| **Migrar uma integração legada para APIs** | Comparei os cadastros dos dois sistemas e simulei as alterações antes de liberar cada rotina. Acompanhei a sincronização de produtos, preços, estoque, pedidos e cancelamentos. |
| **Evitar que um erro prenda a fila de pedidos** | Implementei intervalos e limites de tentativas. Também ajustei o tratamento de falhas temporárias no envio de notas fiscais para que a operação pudesse ser retomada. |
| **Limpar imagens duplicadas de um catálogo** | Desenvolvi uma rotina que preserva a foto principal, remove duplicatas e separa imagens parecidas para revisão. O processamento pode continuar do ponto em que parou. |

## Gestão de Obras · CasaDigitalRP

Desenvolvi um ERP para construtoras e incorporadoras. Ele acompanha o trabalho desde o orçamento até o recebimento dos materiais, as medições de contratos e o controle financeiro por obra.

**Qual fornecedor escolher?** Neste exemplo, a proposta de menor custo chega em 20 dias. A outra chega em 12 e custa R$ 81,17 a mais. O comprador consegue comparar preço, frete, desconto e prazo antes de emitir o pedido.

[![Comparativo de duas cotações de materiais, com frete, desconto e prazo de entrega](imagens/comparativo-cotacoes.png)](imagens/comparativo-cotacoes.png)

<details>
<summary><strong>Ver o painel financeiro e a validação do sistema</strong></summary>

Uma compra de R$ 2.080,00 com metade já paga deixa R$ 1.040,00 em aberto. O painel mostra orçamento, pedido, documento e pagamento como etapas da mesma despesa. Assim, o gestor consegue acompanhar o saldo sem contar o gasto duas vezes.

[![Painel com contas a pagar, recebimentos e saldo por obra](imagens/painel-financeiro.png)](imagens/painel-financeiro.png)

O sistema separa os dados de cada empresa e controla quem pode aprovar alterações. No ensaio de recuperação, restaurei o backup em um banco separado e conferi as 41 tabelas, os vínculos e os saldos.

**Tecnologias** · TypeScript, React, Fastify, PostgreSQL, Docker e Playwright.

</details>

*Versão funcional em ambiente local. As telas usam dados fictícios.*

## Automação e IA aplicada · CasaDigitalRP

**Orçamentos com Gemini e n8n**  
Montei um fluxo que valida o pedido do site e consulta o catálogo no Google Sheets. Quando encontra a solução, o Gemini prepara uma resposta inicial. Quando o pedido foge do catálogo, o fluxo encaminha o caso para análise humana. Nos testes locais, o fluxo passou por oito cenários de entrada e três verificações de configuração.

**Triagem comercial**  
Desenvolvi uma demonstração em que o visitante recebe um protocolo e a equipe acompanha a solicitação em um painel com filtros e histórico. O n8n classifica o pedido e uma API em Node.js registra o atendimento em SQLite. Os 24 cenários de teste da API passaram em ambiente local.

## Experiência técnica

Trabalho com APIs, n8n, JavaScript, TypeScript e SQL nas integrações. Também tenho experiência com Java, Spring Boot, Angular, PO-UI e Progress (TOTVS Datasul).

## Vamos conversar sobre seu projeto?

Me conte quais sistemas você usa, o que precisa acontecer entre eles e onde o processo trava hoje.

[**Falar com Gustavo**](mailto:casadigitalrp@gmail.com) · [LinkedIn](https://www.linkedin.com/in/guga-nascimento)
