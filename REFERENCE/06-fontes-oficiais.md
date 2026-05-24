---
data: AAAA-MM-DD
finalidade: mapa de fontes oficiais (Receita Federal e correlatas) — onde buscar quando há dúvida; hierarquia em divergência
---

# Fontes Oficiais — Onde Buscar Quando Há Dúvida

> Esta Skill destila lições de experiência real, mas as REGRAS são definidas pela Receita Federal. Em caso de divergência ou dúvida específica, **a fonte oficial prevalece**. Este arquivo mapeia onde buscar.

> **Filosofia desta Skill — autossuficiência**: o usuário só precisa fornecer seus **próprios arquivos** (declaração anterior, pré-preenchida, informes oficiais). A Skill traz embutido em [`07-manual-irpf-embutido.md`](07-manual-irpf-embutido.md) o conteúdo destilado de manuais operacionais (códigos de Fichas, regras Lei 14.754, hierarquias de fonte, padrões de erro) que cobre **90%+ dos casos práticos**. As fontes oficiais listadas abaixo são **referência opcional** — consultar apenas quando houver mudança legislativa do exercício ou caso atípico não coberto. O usuário NÃO tem obrigação de baixar manuais antes de começar.

---

## Fontes primárias (referência opcional — consultar quando houver mudança legislativa OU caso atípico)

### 1. Manual de Preenchimento IRPF

- **Local**: `gov.br/receitafederal` → área "Programa IRPF" → "Manual de Preenchimento"
- **Atualização**: a cada exercício (geralmente fev/mar)
- **Cobertura**:
  - Classificação de bens por Grupo / Código
  - Regras de deduções (saúde, educação, dependentes, PGBL, pensão)
  - Novidades do exercício
  - Limites monetários (caps, faixas da tabela progressiva)
  - Procedimentos para situações especiais (espólio, mudança de residência, ganho de capital imobiliário)
- **Recomendação operacional (opcional)**: se houve mudança legislativa no exercício OU se o usuário tem caso atípico, baixar PDF e salvar em `documents/<ano>/manuais-rfb/manual-preenchimento-<ano>.pdf`. Para casos típicos, [`07-manual-irpf-embutido.md`](07-manual-irpf-embutido.md) já basta.

### 2. Perguntão IRPF (Perguntas e Respostas)

- **Local**: `gov.br/receitafederal` → "Centrais de Conteúdo" → "Perguntas e Respostas"
- **Volume típico**: 600-750 perguntas frequentes com resposta oficial
- **Uso**: busca por palavra-chave (offshore, PGBL, dependente, dividendos, etc.). Cobre casos específicos não detalhados no Manual.
- **Recomendação operacional (opcional)**: baixar apenas se a Skill não responder uma dúvida específica do usuário. Salvar em `documents/<ano>/manuais-rfb/perguntao-<ano>.pdf` se baixado.

### 3. Instruções Normativas (IN RFB)

- **Local**: portal `normas.receita.fazenda.gov.br`
- **Quando consultar**:
  - Mudanças legislativas recentes (ex.: Lei 14.754/2023 → IN RFB 2.180/2024)
  - Regulamentação de exercício específico (ex.: IN que institui a obrigatoriedade da DIRPF a cada ano)
- **Frequência**: a Skill traz já capturadas (em [`07-manual-irpf-embutido.md`](07-manual-irpf-embutido.md)) as regras estáveis derivadas da Lei 14.754 + IN 2.180/2024. Consultar IN nova **apenas se** houver mudança legislativa do exercício corrente que afete seu perfil.

### 4. Tabela Progressiva do exercício

- **Local**: Lei do exercício corrente (publicada pela RFB)
- **Conteúdo**: faixas de alíquota (0% / 7,5% / 15% / 22,5% / 27,5%), parcelas a deduzir, limite do desconto simplificado
- **Indispensável para**:
  - Validar o cálculo do imposto devido feito pelo PGD
  - Decidir entre Completa vs Simplificada
- **Atualização**: pode ser atualizada por MP / Lei dentro do exercício — conferir antes de cada ciclo

### 5. Lei 14.754/2023 (offshore + fundos exclusivos)

- **Local**: `planalto.gov.br/ccivil_03/_ato2023-2026/2023/lei/l14754.htm`
- **Quando consultar**: qualquer caso envolvendo aplicações no exterior, entidades controladas no exterior, fundos fechados/exclusivos sob CVM 175
- **Documento complementar**: IN RFB 2.180/2024 (regulamentação)
- **Perguntas e Respostas — Tributação Offshore (RFB)**: documento específico publicado pela RFB com Q&A sobre Lei 14.754

---

## Fontes secundárias (consulta pontual)

### Banco Central — PTAX e taxas oficiais

- **Sisbacen**: `www4.bcb.gov.br/Download/fechamento/`
- **Uso**:
  - PTAX venda 31/12 (Lei 14.754 e conversões em geral)
  - PTAX compra de datas específicas (imposto pago no exterior, etc.)
  - Variações cambiais para validação
- **Conversor de moedas BCB**: `bcb.gov.br/conversao` (consulta pontual)

### B3 / CEI — Informes Consolidados de Renda Variável

- **B3 Investidor**: portal para investidores PF — `b3.com.br`
- **Informe de Custódia Anual**: relatório consolidado de operações em bolsa
- **IRRF Lei 11.033/2004**: a partir do exercício 2026, IRRF de renda variável vem na pré-preenchida; B3 mantém histórico

### Family Office / Contadores / Consultores fiscais

- Se há consolidador, **ele é a fonte primária** de patrimônio + gastos + impostos (ver P1 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md))
- Solicitar relatório anual completo no INÍCIO do ciclo (não na metade nem no final)
- Pedir explicitamente:
  - Saldo patrimonial 31/12/ANO-1 e 31/12/ANO-base por bem
  - Distribuições recebidas no ano (por fonte)
  - Aportes e resgates no ano
  - Imposto pago no exterior (se aplicável)
  - Saídas em caixa (consumo) consolidado

### Memória de cálculo do administrador de fundos

- Para FIP, FIA, FIDC, fundos exclusivos com distribuição/resgate no ano-base
- Solicitar diretamente ao **administrador do fundo** (não ao custodiante)
- A memória de cálculo é a autoridade contábil sobre rendimento distribuído

### Manuais operacionais de instituições financeiras

- Bancos grandes (Itaú, Bradesco, BTG, Santander, XP, etc.) publicam manuais sobre como declarar produtos específicos no IRPF
- **Útil para**:
  - Entender DIRF e como o banco categoriza
  - Detalhes operacionais (PTAX a usar, tratamento de variação cambial, etc.)
- **Limite**: NÃO substitui Manual RFB — verificar consistência. Manuais bancários podem ter viés (interpretação otimista para o cliente).

### Manuais privados (Big Four, escritórios de advocacia)

- Ex.: KPMG, PwC, EY, Deloitte; Pinheiro Neto, Mattos Filho, etc.
- Costumam ser ricos em detalhes operacionais e interpretações técnicas
- Geralmente publicados em parceria com Private Banks (Itaú, Bradesco, BTG)
- **Limite**: orientação técnica, não fonte oficial. Usar como input para decisão, validar contra fonte RFB.

---

## Hierarquia em caso de divergência

Quando duas fontes discordam, prevalece a de maior autoridade:

1. **Manual de Preenchimento RFB do exercício + Instruções Normativas** (autoridade legal — interpretação da própria RFB sobre suas regras)
2. **Lei e atos normativos primários** (Constituição, Lei, LC, MP) — autoridade superior, mas exigem interpretação técnica
3. **Perguntão RFB** (orientação oficial da própria RFB)
4. **Manuais técnicos privados** (Big Four, escritórios) — interpretação técnica qualificada, sem força legal
5. **Manuais de instituições financeiras** (orientação prática, pode ter viés)
6. **Esta Skill** (destilação de experiência real — não substitui fontes oficiais)
7. **Contador / consultor fiscal profissional** (para casos complexos sem resposta clara nas fontes acima)

---

## Como esta Skill se posiciona

Esta Skill é um **guia prático destilado de experiência real + manuais operacionais embutidos**. O usuário precisa fornecer apenas seus **próprios arquivos** (declaração anterior, pré-preenchida atual, informes oficiais coletados ao longo do ano).

A Skill NÃO substitui:

- Contador profissional para casos atípicos (espólio, atividade rural extensiva, mudança de residência fiscal)
- Assessoria jurídica para questões patrimoniais relevantes (stock grants, trusts, reestruturação societária)
- Manual RFB do exercício corrente quando há **mudança legislativa** (faixas IRPF atualizadas, novas regras, caps de dependentes/educação)

**Para 90%+ dos casos práticos, a Skill é autossuficiente. Use como**:
- Plano de execução estruturado (ver [`00-plano-mestre.md`](00-plano-mestre.md))
- Lembrete de princípios e armadilhas (ver [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md) e [`05-truques-e-armadilhas.md`](05-truques-e-armadilhas.md))
- Manual operacional com códigos de Fichas, regras Lei 14.754, padrões de erro (ver [`07-manual-irpf-embutido.md`](07-manual-irpf-embutido.md))
- Templates operacionais (STATUS, checklist, tabela mestra)
- Mapa do PGD (ver [`04-pgd-knowledge-base.md`](04-pgd-knowledge-base.md))

Validar contra fontes oficiais externas **apenas** se: (a) houve mudança legislativa do exercício, (b) caso atípico não coberto, (c) o material embutido não responde a dúvida específica.

---

## Sinais de quando você precisa ESCALAR para fonte oficial / consultor profissional

Marque pendência sempre que:

- [ ] Manual RFB diverge da Skill em ponto material
- [ ] Perguntão RFB tem resposta mais específica para sua situação que a Skill
- [ ] Há mudança legislativa recente (nova Lei, IN) que afeta seu perfil — Skill pode estar defasada
- [ ] Caso atípico não coberto por princípio universal:
  - Espólio (declaração final, partilha)
  - Doação grande recebida/feita no ano (ITCMD + IRPF)
  - Ganho de capital imobiliário complexo (permuta, dação em pagamento, isenções específicas)
  - Mudança de residência fiscal (entrada/saída do Brasil)
  - Stock grant / RSU / Matching / ESOP / Phantom Stock (ver Armadilha 7 em [`05-truques-e-armadilhas.md`](05-truques-e-armadilhas.md))
  - Trust no exterior (Lei 14.754 art. específico)
  - Reestruturação societária no ano (incorporação, cisão, fusão)
  - Atividade rural com prejuízo / arrendamento
  - Atividade autônoma com livro caixa
  - Pensão / sucessão com mais de uma jurisdição

Nesses casos, **escalar para contador / consultor fiscal qualificado**.

---

## Calendário oficial — quando consultar o que

| Momento | Fonte a consultar | Razão |
|---|---|---|
| Início do ciclo (após RFB liberar o exercício) | Notícia oficial do exercício + Manual de Preenchimento + Perguntão | Conhecer prazos, novidades, limites do exercício |
| Antes de tomar decisões irrevogáveis (transparência fiscal, atribuição) | Lei aplicável + IN regulamentadora + Perguntão | Entender consequências de longo prazo |
| Durante o preenchimento — dúvida pontual | Perguntão (busca por palavra-chave) + Manual RFB | Resolver dúvida específica |
| Durante o preenchimento — caso atípico | Consultor fiscal profissional | Cases além do universal |
| Antes de transmitir | "Verificar Avisos e Erros" do PGD + Manual RFB | Validação final |
| Pós-transmissão (em caso de erro) | Manual RFB sobre retificação + Perguntão | Procedimentos de Declaração Retificadora |

---

## Como organizar seus PRÓPRIOS arquivos localmente (foco do usuário)

O que o usuário PRECISA fornecer (vault local, gitignored):

```
documents/<ano>/
├── declaracao-<ano-anterior>.pdf       # PDF da declaração entregue no ano anterior
├── pre-preenchida-<ano>.pdf            # PDF baixado do e-CAC / gov.br
├── informes/                           # informes oficiais de bancos/corretoras/empresas
│   ├── informe-<fonte>-<ano>.pdf
│   └── ...
├── extratos-saude/                     # extratos de plano de saúde por prestador
├── comprovantes-educacao/              # mensalidades pagas no ano
└── ... (demais documentos pessoais)
```

O que é OPCIONAL trazer (apenas se houver dúvida específica não coberta pela Skill):

```
documents/<ano>/manuais-rfb/    # opcional — só baixar se necessário
├── manual-preenchimento-<ano>.pdf
├── perguntao-<ano>.pdf
└── notas-novidades-<ano>.md
```

A Skill traz embutido o conteúdo operacional necessário para a maioria dos casos. Foque em coletar seus próprios documentos.

---

## Páginas vinculadas

- [`00-plano-mestre.md`](00-plano-mestre.md) — playbook de 10 fases
- [`01-codigos-fichas-irpf.md`](01-codigos-fichas-irpf.md) — códigos de Grupos / Códigos
- [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md) — 17 princípios
- [`03-glossario.md`](03-glossario.md) — termos
- [`04-pgd-knowledge-base.md`](04-pgd-knowledge-base.md) — telas e campos do PGD
- [`05-truques-e-armadilhas.md`](05-truques-e-armadilhas.md) — insights táticos
- [`07-manual-irpf-embutido.md`](07-manual-irpf-embutido.md) — manual operacional embutido (códigos de Fichas, Lei 14.754, padrões de erro)
