# Planejamento Estratégico 2027 — com IA

Um prompt para a sua IA (Claude, ChatGPT ou outra) entrevistar você sobre a sua empresa e gerar um **plano estratégico concreto e personalizado para 2027** — com metas por trimestre, projeção financeira em 3 cenários e um plano de ação mês a mês, levando em conta a **reforma tributária** e a instabilidade fiscal.

Criado pelo **Caio Podcast** — podcast de IA aplicada a negócios. A ideia nasceu da conversa com Tiago Ortolani (CEO da Integrale Soluções Empresariais) no Caio Cast, sobre empreendedorismo, gestão e tecnologia na prática.

## Como usar

1. Envie os três arquivos juntos para a sua IA: [`prompt-planejamento-2027.md`](prompt-planejamento-2027.md), [`perfil-empresa.md`](perfil-empresa.md) e [`fontes-oficiais.md`](fontes-oficiais.md). (Se a sua IA não aceitar arquivos, copie o conteúdo do prompt e cole — ele explica como usar os outros dois.)
2. A IA vai conduzir a entrevista em 3 fases: **perfil → pesquisa → plano**.
3. Responda às perguntas, uma por vez. Não precisa saber tudo de cabeça — estimativas valem, desde que você diga que são estimativas.
4. No final, você recebe o plano completo. Revise, ajuste e leve para o seu contador antes de decidir qualquer coisa tributária.

**Tem o MCP do Yzidro?** Use a variante [`prompt-planejamento-2027-mcp.md`](prompt-planejamento-2027-mcp.md): a IA puxa o perfil direto do ERP (RH, financeiro, estoque, cadastro de produto com NCM, produção) e só pergunta o que não está no sistema. Assim que ela lê os arquivos, já começa a entrevista — uma pergunta por vez, em caixa de seleção com opções (e várias respostas quando couber). O fluxo é o mesmo — perfil → pesquisa → plano — mas os números vêm do ERP, não da memória do empresário.

Tempo estimado: 30 a 50 minutos de conversa.

## O que mudou na v2 (dezembro de 2026)

A v1 era um prompt direto: perguntas genéricas e um contexto tributário resumido. A v2 é estruturada em 3 fases e 3 arquivos:

| Arquivo | Para que serve |
|---|---|
| `prompt-planejamento-2027.md` | O prompt em si: conduz a entrevista em 3 fases (perfil → pesquisa → plano) e entrega o plano em 8 blocos |
| `prompt-planejamento-2027-mcp.md` | **Variante MCP + Yzidro ERP:** a IA puxa o perfil direto do ERP (RH, financeiro, estoque, cadastro de produto, produção) e só pergunta ao usuário o que não está no sistema — ideal para testar na base de testes |
| `perfil-empresa.md` | A ficha de personalização: 30 perguntas que montam o perfil real da empresa — funcionários, quantos CNPJs, NCM dos produtos, canais, regime tributário, o que o empresário gosta e não gosta de fazer |
| `fontes-oficiais.md` | Os documentos oficiais que a IA deve consultar antes de afirmar qualquer coisa sobre tributos — leis no Planalto, hubs do governo, Portal do Simples Nacional e as regras do Imposto Seletivo |
| `exemplo.md` | Empresa fictícia com a ficha preenchida e o trecho do plano gerado — incluindo o veredito do Imposto Seletivo |

## O que a IA vai perguntar

- **A empresa:** nome, setor, quem é o dono, tempo de mercado, cidade/estado, o que ele gosta e não gosta de fazer no negócio.
- **Estrutura:** quantos funcionários CLT e PJ, **quantos CNPJs**, filiais.
- **O que vende:** os 5 produtos ou serviços que mais vendem, **código NCM** dos principais, B2B ou B2C, canais de venda, importa ou exporta.
- **Os números:** faturamento, margem, custos fixos e variáveis, ticket médio, clientes, sazonalidade.
- **Tributos hoje:** regime tributário **por CNPJ**, alíquota efetiva, incentivos, créditos, e se vende algum produto sujeito ao Imposto Seletivo.
- **Metas e riscos:** crescimento, contratações, investimento, novos produtos ou canais, o que não pode acontecer.

## O que você recebe no final

1. Diagnóstico (SWOT) com os seus dados — e o perfil da empresa em 5 linhas no topo.
2. Meta 2027 em uma frase, com número.
3. Metas por trimestre (formato OKR).
4. Projeção financeira em 3 cenários (conservador, base e otimista) + linha de impacto da reforma tributária em 2027 **por CNPJ** + **veredito do Imposto Seletivo** (afeta ou não afeta, com produto, NCM e alíquota).
5. Plano de ação mês a mês (primeiro trimestre detalhado), respeitando o que você gosta e não gosta de fazer.
6. Indicadores para acompanhar (KPIs + frequência de revisão).
7. Riscos e plano B.
8. Os 3 próximos passos imediatos (para fazer nesta semana).

Veja um exemplo de como fica em [`exemplo.md`](exemplo.md) — empresa fictícia, com a ficha preenchida e o plano de exemplo.

## Contexto tributário usado (2027)

O prompt já vem com o contexto da reforma tributária brasileira (EC 132/2023, regulamentada pela LC 214/2025, alterada pela LC 227/2026):

- **2026** — ano de teste: CBS 0,9% e IBS 0,1%, sem recolhimento para quem cumpre as obrigações acessórias.
- **2027** — CBS passa a ser cobrada de forma plena; PIS e Cofins são extintos; IPI zerado (exceto Zona Franca de Manaus); IBS em 0,05% estadual + 0,05% municipal; começa o Imposto Seletivo (a partir de 2 de fevereiro de 2027).
- **2029–2032** — ICMS e ISS caem gradualmente (9/10, 8/10, 7/10, 6/10).
- **2033** — ICMS e ISS extintos; IBS e CBS em regime pleno.
- A alíquota de referência da CBS calculada pelo TCU é de **11,3%**, ainda pendente de decisão do Senado — o prompt trata esse número como estimativa, não como fato.

> **Atenção:** a reforma ainda está sendo regulamentada e alguns pontos podem mudar. O plano gerado pela IA **não substitui consultoria contábil, tributária ou jurídica**. Valide todos os pontos tributários com o seu contador antes de tomar qualquer decisão.

## Para empresas de qual tamanho?

Qualquer empresa com faturamento e custos para organizar — do MEI ao médio porte. Se você não tiver algum número, a IA trabalha com estimativas e marca o que é estimativa no plano.

## Contribuindo

Achou uma pergunta faltando, um cenário errado ou uma melhoria no prompt? Abra uma Issue ou um Pull Request. O framework está em evolução.

## Licença

MIT — use, adapte e compartilhe à vontade, mantendo os créditos ao Caio Podcast.
