---
name: irpf-anual
version: 2026.2
description: Auxilia a fazer a Declaração de Ajuste Anual do Imposto de Renda Pessoa Física (IRPF) no Brasil. Estruturado em fluxo de 5 rounds (triagem → 2 arquivos-âncora → análise automática → checklist customizado → execução). Parte do simples (CLT + conta bancária + dependentes) e ativa módulos opcionais (offshore, fundos exclusivos, stock grants, family office) APENAS quando o usuário sinaliza ter esses ativos. Use quando o usuário mencionar IRPF, Imposto de Renda Pessoa Física, declaração anual, ajuste anual, PGD, Receita Federal IRPF, pré-preenchida, ou similar. Não substitui contador.
---

# IRPF Anual — Assistente de Declaração

## Quando esta Skill é útil

Ative-se quando o usuário sinalizar que está fazendo (ou planeja fazer) sua declaração IRPF Brasil — Declaração de Ajuste Anual da Pessoa Física. Sinais típicos:
- "Vou fazer minha declaração IRPF"
- "Preciso declarar IR"
- "Como preencher a ficha X do PGD?"
- "Quero auditar minha pré-preenchida"
- "Tenho dúvida sobre dedução de saúde/educação/PGBL/dividendos"
- (Sinais opcionais para perfis complexos) "Tenho offshore", "Lei 14.754", "RSU", "fundos exclusivos"

## Premissas de uso

- **Default assumido**: declaração SIMPLES (CLT, dependentes, conta bancária, talvez imóvel). A maioria das pessoas. A Skill **não pressupõe complexidade**.
- **Cobre todos os perfis**: ativa módulos opcionais (offshore, family office, stock grants, fundos exclusivos, RV intensa) APENAS quando o usuário sinaliza que tem esse tipo de ativo.
- **Público**: usuários que já entregaram pelo menos UMA declaração IRPF anteriormente (não é tutorial para primeira declaração).
- **Não substitui contador**: para casos muito complexos (espólio, atividade rural extensiva, ganhos de capital imobiliários múltiplos), recomendar contador profissional.
- **Atualização anual**: regras IRPF mudam a cada exercício; consultar Manual Oficial RFB e Perguntão antes de aplicar.

## Como esta Skill opera — Fluxo de 5 Rounds

O fluxo de 5 rounds é o mesmo para qualquer perfil — o que muda é a **profundidade** de cada etapa. Para perfil Tipo S, o ciclo inteiro pode caber em 1-3 dias com pouco material. Para Tipo C, leva 7-14 dias e ativa todos os módulos opcionais.

### Round 1 — Triagem rápida (5 perguntas, ~2 min)

Faça estas 5 perguntas. As 2 primeiras detectam o **TIPO de perfil** (S/M/C) — não pressuponha complexidade antes da resposta.

1. **Como é sua renda principal?**
   - (a) Só CLT (1 empregador) — sinal de Tipo S
   - (b) CLT + outras fontes (PJ, autônomo, conselho, aluguel) — sinal de Tipo M
   - (c) Múltiplas fontes + sócio de empresa(s) + family office/contador — sinal de Tipo C

2. **Quais destes ativos você tem?** (marque todos que se aplicam)
   - Conta bancária / poupança / CDB / Tesouro Direto — universal
   - Imóvel próprio — Tipo S ou M
   - Veículo — Tipo S ou M
   - Ações ou FIIs em corretora — Tipo M
   - Fundos de investimento (multimercado, ações, FIPs) — Tipo M ou C
   - Participações societárias (sócio de empresa) — Tipo M ou C
   - Conta/ativos no EXTERIOR (offshore, broker estrangeiro) — Tipo C (ativa Lei 14.754)
   - Stock options / RSU / Matching — Tipo C (ativa módulo stock grants)
   - PGBL/VGBL — qualquer perfil

3. **Houve mudanças MATERIAIS no último ano?** (novo emprego, compra/venda de imóvel, casamento/divórcio, mudança em dependentes, herança/doação significativa, abertura de empresa, abertura de conta no exterior)

4. **Quantas horas você tem disponíveis para o ciclo?** (<5h / 5-15h / 15h+)

5. **Prazo até a entrega** (em dias)?

Com base nas respostas, **classifique o perfil** e dimensione o esforço:
- **Tipo S — Simples** (CLT + <5 bens domésticos + sem RV + sem exterior): ciclo de 1-3 dias, sem módulos opcionais
- **Tipo M — Médio** (múltiplas fontes ou RV ou dependentes ativos ou 5-30 bens): ciclo de 3-7 dias, alguns módulos opcionais
- **Tipo C — Complexo** (exterior, family office, fundos exclusivos, stock grants, 30+ bens): ciclo de 7-14 dias, ativar todos os módulos

### Round 2 — Coleta dos 2 arquivos-âncora

Independente do perfil, solicite ao usuário:

- **Declaração do ano anterior (PDF)** — gerada pelo PGD anterior ou baixada do e-CAC
- **Pré-preenchida atual (PDF)** — baixada do gov.br > Meu Imposto de Renda > Pré-preenchida (geralmente disponível a partir de fim de fevereiro)

Em Claude.ai: usuário anexa ao Project. Em Claude Code: usuário salva em pasta local e indica o caminho.

### Round 3 — Análise automática

Com os 2 PDFs em mãos, extraia (proporcional ao perfil):

**Identificação + composição familiar** (universal):
- Nome, CPF, endereço, ocupação
- Tipo de declarante (CLT, autônomo, empresário, aposentado)
- Dependentes (quantos, CPFs, datas)
- Alimentandos (quantos, CPFs, processo judicial — se houver)

**Perfil fiscal** (universal):
- Modelo usado (completa ou simplificada)
- Imposto pago/restituído no ano anterior
- Recibo da declaração anterior

**Perfil patrimonial — Ficha Bens** (universal, mas profundidade varia):
- Total declarado em 31/12 anterior
- Distribuição por Grupo (01 Imóveis, 02 Veículos, 03 Participações, 04 Aplicações, 05 Créditos, 06 Contas, 07 Fundos, 99 Outros)
- Quantos bens
- **Identificar padrões críticos**:
  * Bens 0,00 → 0,00 (fantasmas) → marcar para excluir (universal)
  * Imóveis → coletar IPTU/condomínio (se houver)
  * Bens no exterior (Localização ≠ 105) → **ativar módulo Lei 14.754** (opcional)
  * Participações societárias → solicitar informe da empresa (opcional)
  * Múltiplos fundos → solicitar informes administradores (opcional)

**Perfil de rendimentos** (universal):
- Ficha 4: quantas fontes pagadoras PJ?
- Ficha 5: rendimentos PF / Carnê-Leão? (se houver — opcional)
- Ficha 6 Isentos: dividendos? CRIs/LCAs? Variação cambial? (se houver)
- Ficha 7 Exclusivos: JCP? Fundos? **Lei 14.754?** (módulo opcional)

**Renda Variável** (opcional — só se aplicar): operações comuns? Day-trade? FIIs? Prejuízo a compensar?

**Pagamentos Dedutíveis (Ficha 11)** (universal): plano de saúde, médicos, educação, PGBL, pensão?

**Saída**: resumo executivo do perfil (1 página) confirmando classificação Tipo S/M/C.

### Round 4 — Checklist customizado + perguntas cirúrgicas

**(A) Checklist de documentos** — específico para o perfil detectado. Veja [`TEMPLATES/checklist-documentos.md`](TEMPLATES/checklist-documentos.md). Os itens 🔴 (universais) valem para todos; os 🟡 (condicionais) só aparecem se o perfil sinalizou que se aplica.

**(B) Perguntas cirúrgicas** — apenas o que não dá pra deduzir da análise:
- Mudanças desde último ciclo (bens vendidos/novos, fontes pagadoras alteradas)
- Sub-perguntas condicionais por perfil (só fazer as relevantes — não perguntar sobre offshore se a pessoa é CLT puro)
- Decisões metodológicas (modelo completa vs simplificada, parcelamento, restituição)

### Round 5 — Execução do plano

Com Rounds 1-4 concluídos, execute o plano-mestre seguindo as 10 fases. Para perfis simples, várias fases são triviais ou pulam direto:

0. Preparação macro (universal — manuais RFB, PTAX se houver exterior)
0.5. Estudo dos manuais oficiais RFB (universal — proporcional ao perfil)
1. Coleta exaustiva (proporcional ao perfil — Tipo S = 2-3 informes; Tipo C = dezenas)
2. Parse exaustivo
3. Reconciliação item-a-item
4. Foto inicial + Consistência (universal — Δpatrimônio = renda − gastos)
5. Simulação imposto
6. Tabela mestra de preenchimento (proporcional)
6.5. PGD Knowledge Base (opcional — se for usar automação)
7. Preenchimento PGD
8. Pente fino final
9. Entrega

Plano completo: [`REFERENCE/00-plano-mestre.md`](REFERENCE/00-plano-mestre.md)

## Exemplo concreto — fluxo Tipo S (perfil simples)

Para ilustrar que a Skill **não pressupõe complexidade**, eis um exemplo de execução completa para perfil Tipo S:

**Perfil**: CLT em uma empresa, 1 conta corrente Itaú, 1 poupança Itaú, 1 imóvel próprio (já declarado em ciclos anteriores), 2 filhos como dependentes, plano de saúde Bradesco, escola particular.

**Round 1** (triagem): 1.a (CLT puro), 2 (conta + imóvel + PGBL), 3 (nenhuma mudança material), 4 (~5h), 5 (15 dias). → **Tipo S confirmado**.

**Round 2**: usuário envia declaração 2025 + pré-preenchida 2026.

**Round 3**: Claude extrai: 1 fonte pagadora (empregador), 4 bens (CC Itaú, Poupança Itaú, Imóvel, talvez algum CDB), 2 dependentes ativos, sem offshore, sem fundos, sem RSU. Confirma Tipo S.

**Round 4 — checklist mínimo**:
- 🔴 Informe de rendimentos do empregador
- 🔴 Informes Itaú (CC, Poupança, qualquer aplicação)
- 🔴 Extrato anual plano de saúde (Bradesco) com reembolsos por prestador
- 🔴 Comprovante anual da escola (mensalidades pagas)
- 🔴 Informe PGBL (se houver)
- Itens 🟡 (offshore, RSU, fundos exclusivos, family office) **NÃO se aplicam — pular**

**Round 5 — execução abreviada**:
- Importar pré-preenchida no PGD
- Conferir Ficha 4 (rendimentos PJ) vs informe empregador → bate? OK
- Conferir Ficha Bens vs informes Itaú + escritura imóvel → bate? OK
- Lançar Ficha 11 (plano de saúde com netting por prestador, escola com cap por filho, PGBL)
- Cheque de consistência rápido: salário líquido + IRRF − gastos ≈ ΔPatrimônio
- Verificar Avisos e Erros do PGD
- Submeter

**Total**: 1-3 dias, sem ativar nenhum módulo complexo. Os princípios universais (P2 hierarquia de fontes, P3 reconciliação item-a-item, P13 netting plano de saúde, P14 pré-preenchida nunca é source of truth, P16 batches pequenos, P17 STATUS.md) continuam valendo — só são aplicados em escala menor.

## Princípios fundamentais (18 princípios)

Esta Skill opera segundo 18 princípios destilados de execução real. **Nem todos se aplicam a todos os perfis** — abaixo, classificados em UNIVERSAIS (todos os perfis) e OPCIONAIS (só se aplicáveis):

### Universais (qualquer perfil — S, M ou C)
- **P2 — Hierarquia de fontes**: informe oficial > pré-preenchida (memória do fundo entra se houver fundos)
- **P3 — Reconciliação ITEM A ITEM** (nunca agregada)
- **P4 — Parse EXAUSTIVO de todos os informes** no início
- **P5 — Cheque de consistência contínuo** (gap <0,1% do patrimônio = OK)
- **P6 — Tabelas oficiais, calendário RFB** no checklist desde o dia 1 (PTAX só se tiver exterior)
- **P7 — Tabela mestra "linha PGD ↔ bem"** antes de abrir o programa
- **P10 — PGBL é parte do patrimônio real** (mesmo fora de Bens) — se tiver PGBL
- **P11 — FGTS/FMP-FGTS e sub-ativos de fundos exclusivos** NÃO declaram individualmente
- **P12 — DARFs documentados** com data e valor
- **P13 — Hierarquia para Pagamentos Dedutíveis**: plano de saúde > NFS-e > pré
- **P14 — Pré-preenchida**: NUNCA é source of truth (apenas ponto de partida + detector + validação cruzada)
- **P15 — Pré como alarme de coleta**: cada fonte na pré → checklist de informe oficial
- **P16 — Batches pequenos com self-review** (2-4 itens, não 10+)
- **P17 — STATUS.md sempre atualizado** (save game do ciclo)
- **P18 — Cheque de consistência em regime CAIXA** (não competência): DARFs/pensões/aportes contam quando o dinheiro saiu/entrou, não quando foram acordados

### Opcionais (só ativam se o perfil sinalizou)
- **P1 — Family office/consolidador é fonte primária** — apenas se houver family office ou consolidador
- **P8 — RSU/Stock grants** com orientação jurídica POR ESCRITO — apenas se houver stock grants
- **P9 — Lei 14.754**: 4 componentes claros (saldo bem, crédito a receber, aporte, imposto) — apenas se houver controlada/ativos no exterior

Detalhamento completo em [`REFERENCE/02-licoes-aprendidas.md`](REFERENCE/02-licoes-aprendidas.md).

## Arquivos disponíveis nesta Skill

### REFERENCE/
- `00-plano-mestre.md` — plano completo (Fases 0-9, todos os princípios e procedimentos)
- `01-codigos-fichas-irpf.md` — referência de códigos por Grupo (Ficha 14 Bens) + Fichas 6/7 Rendimentos + Ficha 11 Pagamentos
- `02-licoes-aprendidas.md` — 18 princípios detalhados + tipos comuns de erro + truques aprendidos
- `03-glossario.md` — termos técnicos (FIP, FIA, JCP, Lei 14.754, regime opaco vs transparência, etc.)

### TEMPLATES/
- `STATUS.md` — save game perpétuo do ciclo (P17)
- `checklist-documentos.md` — checklist customizável de documentos a coletar (Tipo S/M/C)
- `tabela-mestra-bens.md` — estrutura de reconciliação por bem

## Disclaimer

Este é um demo educacional. NÃO substitui contador ou consultor fiscal profissional. As regras IRPF mudam anualmente — sempre consultar o Manual de Preenchimento Oficial RFB e o Perguntão IRPF do exercício corrente.

Uso por sua conta e risco. Os autores não se responsabilizam por declarações entregues incorretamente.
