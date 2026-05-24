# IRPF Anual — Skill para Claude

Auxiliar para Declaração de Ajuste Anual do Imposto de Renda Pessoa Física no Brasil, estruturado como Skill empacotada para uso com Claude.

**Funciona melhor nos modos Cowork e Code** do aplicativo desktop do Claude (modos que dão filesystem e execução de comandos). Funciona também no modo Chat / claude.ai web via Projects + Knowledge, com algumas limitações.

## O que esta Skill faz

Conduz o usuário em um **fluxo de 5 rounds** para fazer a declaração IRPF — partindo do simples (CLT, dependentes, conta bancária) e ativando módulos avançados apenas quando o perfil exige:

1. **Triagem** (5 perguntas curtas — detectam o TIPO de perfil)
2. **Coleta dos 2 arquivos-âncora** (declaração anterior + pré-preenchida)
3. **Análise automática** (Claude extrai perfil patrimonial e fiscal)
4. **Checklist customizado + perguntas cirúrgicas** (apenas o que mudou ou não dá pra deduzir)
5. **Execução do plano** (10 fases: coleta, parse, reconciliação, simulação, preenchimento, entrega)

A Skill **assume Tipo S (simples) como default**. Módulos opcionais (offshore/Lei 14.754, fundos exclusivos, family office, stock grants, RV intensa) só são ativados quando o usuário sinaliza ter esses ativos.

## Cobertura por perfil

- **Tipo S — Simples**: CLT + <5 bens domésticos + sem RV + sem exterior (ciclo: 1-3 dias)
- **Tipo M — Médio**: múltiplas fontes ou RV ou 5-30 bens (ciclo: 3-7 dias)
- **Tipo C — Complexo**: exterior, family office, fundos exclusivos, stock grants, 30+ bens (ciclo: 7-14 dias)

A maioria das pessoas é **Tipo S**. A Skill foi desenhada para essa maioria — sem assumir complexidade.

## Para quem é

- Pessoa que **já entregou pelo menos UMA declaração IRPF antes**
- Tem **familiaridade básica com IA conversacional** (Claude, ChatGPT, etc.)
- Quer **ganhar precisão e eficiência** com auxílio de IA
- Aceita que esta é uma **ferramenta de assistência**, não substituto de contador profissional

## Para quem NÃO é

- Primeira declaração IRPF (use Manual oficial RFB e Perguntão antes)
- Casos muito específicos: espólio, atividade rural extensiva, ganhos de capital imobiliários múltiplos (consulte contador)
- Quem busca substituto de contador profissional (esta Skill é assistência, não substituição)

## Como instalar

Guia rápido — detalhes completos em [`INSTALL.txt`](INSTALL.txt).

### Opção A — Modo Cowork (app desktop, recomendada)

```bash
# 1. Descompactar o release e instalar a Skill (escopo usuário)
mkdir -p ~/.claude/skills
cp -r irpf-anual-skill ~/.claude/skills/irpf-anual
```

Então no app desktop do Claude, modo **Cowork** → barra lateral esquerda → **Projects** → **+** → "Start from scratch" (ou "Use an existing folder" apontando para sua pasta do ano). Inicie a conversa pedindo para usar a skill `irpf-anual`.

### Opção B — Claude Code (modo Code do app ou CLI/IDE)

```bash
# Escopo usuário (mesma path do Cowork — instala uma vez, vale para ambos):
mkdir -p ~/.claude/skills
cp -r irpf-anual-skill ~/.claude/skills/irpf-anual

# OU escopo de projeto específico:
mkdir -p <seu-projeto>/.claude/skills/
cp -r irpf-anual-skill <seu-projeto>/.claude/skills/irpf-anual
```

A Skill fica disponível em qualquer sessão Claude Code (terminal ou IDE) ou no modo Code do app desktop.

### Opção C — Chat / claude.ai web (limitado)

Em [claude.ai](https://claude.ai) → **Projects** → criar Project novo → arrastar arquivos da pasta `irpf-anual-skill/` para **Knowledge** do Project. Funciona, mas o modo Chat não executa comandos locais (limitado para perfis Tipo M ou C). Ver [`INSTALL.txt`](INSTALL.txt) para detalhes.

## Como usar (depois de instalada)

Abrir conversa e começar com algo como:

> "Vou fazer minha declaração IRPF [ano-exercício, ex: 2027]. Pode me ajudar?"

Claude identifica a Skill e inicia o **Round 1** (triagem com 5 perguntas — as 2 primeiras detectam o tipo de perfil).

Siga o fluxo conforme orientado.

### Exemplo de uso — perfil Tipo S (simples)

> Você: "Preciso fazer minha declaração 2027. Sou CLT, tenho dois filhos como dependentes, conta no Itaú e um imóvel."
>
> Claude (Round 1): faz 5 perguntas, detecta Tipo S
>
> Claude (Round 4): produz checklist com 5-6 itens (informe empregador, informes Itaú, extrato plano de saúde, comprovante escola, PGBL). NÃO pergunta sobre offshore, fundos exclusivos ou RSU.
>
> Claude (Round 5): execução em ~1-3 dias, sem ativar módulos opcionais.

### Exemplo de uso — perfil Tipo C (complexo)

> Você: "Preciso fazer minha declaração 2027. Tenho family office, controlada no exterior (Lei 14.754), RSUs da empresa, vários fundos."
>
> Claude (Round 1): detecta Tipo C nas perguntas 1 e 2
>
> Claude (Round 4): checklist completo com itens 🔴 universais + 🟡 ativos (Lei 14.754, stock grants, family office)
>
> Claude (Round 5): execução em 7-14 dias, todos os 18 princípios em uso, módulos opcionais (P1, P8, P9) ativados.

## Estrutura do repositório

```
irpf-anual-skill/
├── SKILL.md                         # manifesto (Claude lê automaticamente)
├── README.md                        # este arquivo
├── CHANGELOG.md                     # histórico de versões por exercício IRPF
├── REFERENCE/
│   ├── 00-plano-mestre.md           # plano completo (Fases 0-9 + 18 princípios)
│   ├── 01-codigos-fichas-irpf.md    # referência de códigos por Grupo
│   ├── 02-licoes-aprendidas.md      # 18 princípios + truques aprendidos + tipos comuns de erro
│   ├── 03-glossario.md              # termos técnicos (FIP, FIA, JCP, Lei 14.754, etc.)
│   ├── 04-pgd-knowledge-base.md     # mapa estrutural do PGD (ficha a ficha, quirks)
│   ├── 05-truques-e-armadilhas.md   # 11 truques táticos + 15 armadilhas
│   ├── 06-fontes-oficiais.md        # hierarquia de fontes oficiais + quando escalar
│   └── 07-manual-irpf-embutido.md   # destilado do manual IRPF embutido (19 seções)
└── TEMPLATES/
    ├── STATUS.md                    # save game do ciclo
    ├── checklist-documentos.md      # checklist customizável por perfil (S/M/C)
    └── tabela-mestra-bens.md        # estrutura de reconciliação
```

## Princípios fundamentais

A Skill foi destilada de mais de 30 horas de execução real de uma declaração IRPF complexa (perfil Tipo C com offshore, family office, fundos exclusivos, stock grants). Captura 17 princípios — **14 universais** (aplicam a qualquer perfil) e **3 opcionais** (apenas se o perfil exigir).

Universais:
- Hierarquia de fontes: informe oficial > pré-preenchida (NUNCA confiar cegamente na pré)
- Reconciliação item-a-item, nunca agregada
- Parse exaustivo de TODOS os informes no início
- Cheque de consistência patrimonial contínuo (gap aceitável <0,1%)
- Tabela mestra "linha PGD ↔ bem" antes de abrir o programa
- Batches pequenos com self-review (2-4 itens por vez)
- STATUS.md atualizado a cada checkpoint (save game)
- Plano de saúde como fonte primária de Pagamentos Dedutíveis (netting por prestador, nunca por % médio)

Opcionais:
- P1 Family Office (só se houver consolidador)
- P8 Stock Grants (só se houver RSU/Matching/ESOP)
- P9 Lei 14.754 (só se houver ativos/controlada no exterior)

Detalhamento completo em `REFERENCE/02-licoes-aprendidas.md`.

## Limitações conhecidas

- **Regras IRPF mudam anualmente**: PTAX, alíquotas, novas leis (ex.: Lei 15.270/2025 IRPFM 10%, LC 224/2025 JCP 17,5% — vigência exercício 2027). Sempre consultar Manual RFB do exercício corrente.
- **Sem execução de código no Claude.ai**: PDFs protegidos por senha precisam ser abertos manualmente pelo usuário.
- **Sem garantia de cobertura 100% das situações**: casos atípicos podem exigir orientação profissional.
- **Demo, não produto**: probabilidade de manutenção contínua pelos autores é baixa.

## Versionamento

A cada exercício IRPF (anual), bump na versão da Skill conforme mudanças legislativas. Veja `CHANGELOG.md` para histórico.

## Atualização para o exercício corrente

Antes de cada uso anual, verificar:

1. **Manual de Preenchimento IRPF** (gov.br/receitafederal/programa-irpf) — exercício atual
2. **Perguntão IRPF** (gov.br/receitafederal/perguntao) — exercício atual
3. **Instrução Normativa do ano** (publicada em fev/mar de cada ano)
4. **Tabela Progressiva** do exercício
5. **PTAX 31/12 do ano-base** (BCB Sisbacen) — apenas se tiver ativos em moeda estrangeira

Se o Manual RFB do exercício corrente difere da Skill, **prevalece o Manual**.

## Origem

Esta Skill foi desenvolvida em colaboração entre um contribuinte real e o Claude (Anthropic) durante a execução de um ciclo IRPF complexo. É uma destilação sanitizada das lições aprendidas — sem dados pessoais do contribuinte original. Bancos mencionados como exemplos genéricos (Itaú, BTG, Bradesco, etc.) são marcas públicas; cada usuário terá seu próprio conjunto de custodiantes.

Apesar da origem ser um perfil complexo, a Skill foi refatorada para **partir do simples** — porque a maioria das pessoas tem declaração simples.

## Disclaimer

**Este é um demo educacional sem garantias.**

- NÃO substitui contador ou consultor fiscal profissional
- As regras IRPF mudam anualmente e podem invalidar partes desta Skill
- Sempre consultar Manual Oficial RFB e Perguntão do exercício corrente
- Uso por sua conta e risco — os autores não se responsabilizam por declarações entregues incorretamente
- Para situações complexas ou de alto valor, consulte um contador profissional

## Licença

[MIT License](LICENSE) — uso, modificação e distribuição permitidos com atribuição. Sem garantia.
