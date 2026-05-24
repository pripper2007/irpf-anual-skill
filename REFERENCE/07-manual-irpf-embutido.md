---
data: 2026-05-24
versao: 2026.2
fonte: destilado de manuais operacionais de wealth planning + experiência real de execução de IRPF complexo
finalidade: conhecimento operacional embutido para uso autossuficiente da Skill — códigos, regras, casos típicos
---

# Manual IRPF Embutido — Conhecimento Operacional

> **Aviso**: este arquivo destila conhecimento de manuais operacionais (bancos privados, wealth planners) para que a Skill seja autossuficiente em 90%+ dos casos práticos. **NÃO substitui** o Manual RFB do exercício corrente quando o usuário enfrenta:
> - mudanças legislativas do ano (cap dependentes, faixas IRPF, novas regras)
> - casos extremos (espólio, atividade rural extensiva, mudança de residência fiscal)
>
> Para esses casos, o Manual RFB do exercício é a referência. Para tudo o mais, este arquivo basta.

---

## 1. Obrigatoriedade de declarar (gatilhos)

Pessoa física residente no Brasil é obrigada se incorrer em QUALQUER um dos critérios abaixo. Valores são da DIRPF 2026 (ano-base 2025) — confirmar limiares atualizados em cada exercício.

| Critério | Limiar (ano-base 2025) |
|----------|------------------------|
| Rendimentos tributáveis (ajuste anual) | > R$ 35.584,00 |
| Rendimentos isentos / não tributáveis / exclusivos | > R$ 200.000,00 |
| Ganho de capital em alienação OU operações em bolsa | > R$ 40.000,00 ou apuração de ganhos líquidos |
| Atividade rural — receita bruta | > R$ 177.920,00 |
| Posse de bens/direitos em 31/12 | > R$ 800.000,00 |
| Passou à condição de residente em qualquer mês | Sempre |
| Vendeu imóvel residencial com opção de isenção (180d) | Sempre |
| Tem entidade controlada no exterior (Lei 14.754) | Sempre |
| Titular de trust ou similar estrangeiro em 31/12 | Sempre |
| Auferiu lucros/dividendos de entidades no exterior (Lei 14.754) | Sempre |

**Regra de bolso**: se a pessoa tem patrimônio relevante OU rendimentos múltiplos OU qualquer ativo no exterior, declara.

---

## 2. Calendário e prazos (modelo anual)

| Marco | Quando (típico) |
|-------|-----------------|
| Pré-preenchida disponível | 2ª quinzena de fevereiro (Centro Virtual de Atendimento — e-CAC) |
| "Meu Imposto de Renda" abre | 20 de março |
| Prazo final de entrega | Última semana útil de maio |
| 1ª quota / quota única | Último dia útil do mês de entrega |
| Demais quotas | Mensais, último dia útil de cada mês |

**Multa por atraso**:
- Com imposto devido: 1% ao mês s/ imposto, mínimo R$ 165,74, máximo 20% do imposto.
- Sem imposto devido: R$ 165,74 fixo.

**Restituição**: 5 anos para pleitear, contado a partir de 31/12 do ano-calendário.

---

## 3. Quando "Meu Imposto de Renda" (online) NÃO pode ser usado

Forçar uso do **PGD instalado** quando o contribuinte tem:
- Ganhos de capital em alienação de bens/direitos no Brasil
- Ganhos de capital em alienação de bens/direitos/aplicações no exterior
- Ganhos de capital em moeda estrangeira em espécie acima de USD 5.000/ano
- Lucro isento na venda de imóvel residencial com aplicação em outro imóvel
- IRRF de 0,005% (dedo-duro) em operações de bolsa
- Demonstrativos de atividade rural, ganho de capital, renda variável

Acima de R$ 5.000.000 em qualquer categoria (tributáveis, isentos, exclusivos, OU pagamentos a PF/PJ) — exige certificado digital ou selo ouro/prata gov.br.

---

## 4. Dependentes — regras práticas

| Categoria | Limites |
|-----------|---------|
| Cônjuge/companheiro | Sempre (companheiro: filho em comum OU 5+ anos de convívio) |
| Filhos/enteados | Até 21 anos (ou 24 se cursando ensino superior/técnico de 2º grau) |
| Irmãos/netos/bisnetos com guarda judicial | Até 21 (ou 24 se cursando faculdade); qualquer idade se incapacitado |
| Pais/avós/bisavós | Rendimentos do ano ≤ ~R$ 28.467,20 (limite atualiza anualmente) |
| Menor pobre sob guarda | Até 21 anos |
| Pessoa absolutamente incapaz sob tutela/curatela | Sempre |

**Dedução por dependente**: ~R$ 2.275,08/ano (~R$ 189,59/mês × 12). Atualiza anualmente.

**Cap educação por dependente**: ~R$ 3.561,50/ano. Atualiza anualmente.

**Atenção dos erros comuns**:
- Filho com 22+ anos não cursando faculdade → REMOVER.
- "Mora com titular = Sim/Não" — preencher conforme realidade; "Sim" facilita malha fina mas é regra factual.
- Alimentando (pensão judicial) NÃO é dependente — vai em ficha própria.

### 4.1. Validações cirúrgicas Ficha 3 (Alimentandos) e Ficha 2 (Dependentes)

Campos sensíveis à malha fina — preencher com cuidado:

**Dependentes (Ficha 2)**:
- CPF obrigatório a partir de qualquer idade (inclusive recém-nascido).
- Data de nascimento exata (DD/MM/AAAA).
- Grau de parentesco preciso (filho, enteado, pai/mãe, etc.).
- "Reside com o titular": preencher conforme a realidade. Resposta "Sim" facilita validação cruzada de despesas dedutíveis pagas pelo titular; "Não" exige documentação adicional.

**Alimentandos (Ficha 3)**:
- **CPF do alimentando**: obrigatório (mesmo se criança). Sem CPF, declaração trava.
- **Decisão judicial**: número do processo (formato CNJ 7-2-4-1-2-4), vara, comarca, data da decisão. Não inventar — usar o documento original.
- **Vara/Comarca**: o campo do PGD tem limite de caracteres. Para varas com nome longo, abreviar (ex.: "8a Vara Família RJ" cabe; "Oitava Vara da Família e Sucessões da Comarca da Capital" não cabe). NÃO usar pontuação extra ("8.ª" vira "8a").
- **Tipo de obrigação**: alimentos × homologação de acordo × decisão judicial — escolher o que consta na decisão.
- **Valor pago no ano**: regime CAIXA (ver P18). Se não foi pago no ano, NÃO informar como pago.

**Padrão de erro comum**: dependente "mora com titular = Não" preenchido por engano quando a criança mora junto. Causa: importação de declaração anterior em que o campo veio errado e ninguém corrigiu. Conferir item-a-item.

---

## 5. Códigos da Ficha Bens e Direitos — referência rápida

### Grupos principais

| Grupo | Tema | Códigos mais usados |
|-------|------|---------------------|
| 01 | Bens Imóveis | 01 prédio residencial, 02 prédio comercial, 03 galpão, 11 apartamento, 12 casa, 13 terreno, 14 terra nua, 15 sala/conjunto, 19 outros |
| 02 | Bens Móveis | 01 veículo automotor, 02 aeronave, 03 embarcação, 04 joias/quadros/objetos arte, 99 outros |
| 03 | Participações Societárias | 01 ações (inclusive bolsa), 02 quotas/quinhões, 05 demais participações |
| 04 | Aplicações e Investimentos | 01 depósito poupança, 02 títulos públicos/privados sujeitos a IR (Tesouro, CDB, RDB), 03 títulos isentos (LCI/LCA/LCD/CRI/CRA/LIG/Debêntures Infra), 99 outras aplicações |
| 06 | Depósito Vista e Numerário | 01 conta corrente/pagamento, 02 dinheiro em espécie BRL, 03 dinheiro em espécie moeda estrangeira |
| 07 | Fundos | 01 fundos sujeitos a come-cotas (Lei 14.754), 02 FIAGRO, 03 FII, 04 fundos de ações/FMP-FGTS, 06 FIP/FIDC entidade de investimento, 08 ETF renda fixa, 10 FI-Infra/FIDC alíquota 0%, 99 fundos no exterior (Lei 14.754) |
| 99 | Outros Bens e Direitos | 06 VGBL, 09 demais créditos, 13 plano de capitalização, 99 outros |

### Decisão prática — "que código uso para X?"

| Tenho... | Grupo | Código |
|----------|-------|--------|
| Conta corrente em banco BR | 06 | 01 |
| Poupança em banco BR | 04 | 01 |
| CDB / Tesouro Direto | 04 | 02 |
| LCI / LCA / CRI / CRA / LIG | 04 | 03 |
| Debêntures incentivadas (Lei 12.431) | 04 | 03 |
| Ações listadas em bolsa | 03 | 01 |
| Quotas de empresa fechada (LTDA) | 03 | 02 |
| FII | 07 | 03 |
| FIAGRO | 07 | 02 |
| Fundo multimercado/RF abertos (Lei 14.754) | 07 | 01 |
| FI-Infra (alíquota 0%) | 07 | 10 |
| FIP/FIDC entidade de investimento | 07 | 06 |
| FIA — Fundo de Ações | 07 | 04 |
| ETF de renda fixa | 07 | 08 |
| VGBL | 99 | 06 |
| Imóvel apartamento | 01 | 11 |
| Veículo | 02 | 01 |
| Conta no exterior (não remunerada) | 06 | 01 (Localização ≠ 105) |
| Bond/título de dívida no exterior | 04 | 99 (Localização ≠ 105) |
| Fundo no exterior (Lei 14.754) | 07 | 99 |
| Ações empresa estrangeira (controlada) | 03 | 01 ou 02 (Localização ≠ 105) |
| Imóvel no exterior | 01 | conforme tipo (Localização ≠ 105) |
| **Crédito de dividendos a receber de controlada (Lei 14.754)** | mesmo grupo/código da controlada (não há código específico — anotar em Discriminação) |
| **Usufruto** (eu sou usufrutuário) | linha separada, valor simbólico R$ 1,00, anotar em Discriminação |

### Campo "Bem com Usufruto" (novidade IRPF 2026)

- Marcado pelo **nu-proprietário** (quem detém a propriedade mas não usufrui).
- Rendimentos pertencem ao usufrutuário (declarados por ele).
- Para fundos sujeitos a come-cotas: o come-cotas é recolhido em nome do usufrutuário (Lei 14.754, art. 36).

### 5.1. Eventos societários extraordinários (incorporação, cisão, fusão, redução de capital)

Quando uma empresa em que você é sócio sofre incorporação, cisão, fusão ou redução de capital no ano-base, o tratamento NÃO é simples "removeu antiga / criou nova":

**Incorporação** (Empresa A absorvida por Empresa B):
- Na declaração do ano-base: **bem da Empresa A "incorporada em DD/MM/AAAA" com saldo final R$ 0,00** (anotar em Discriminação o evento + nº de quotas emitidas pela sucessora).
- **Empresa B (sucessora)**: saldo aumentado para refletir as novas quotas recebidas. O **custo das antecessoras é mantido na sucessora** (Lei 9.249/95, art. 22 — não é ganho de capital). Anotar em Discriminação: "incorporou Empresa A em DD/MM/AAAA, +N quotas pelo custo R$ X".
- Sucessora NÃO tem rendimento — apenas absorveu quotas a custo histórico.

**Cisão** (Empresa A dividida em A' + A''):
- Empresa A original: saldo reduzido proporcionalmente ao patrimônio cindido.
- Nova empresa (A'' ou Empresa C): bem novo, custo proporcional à parcela cindida.
- Anotar em Discriminação de ambas: "cindida de Empresa A em DD/MM/AAAA — proporção X%".

**Redução de capital com devolução de bens/dinheiro**:
- Reduz o saldo do bem na Ficha 14 (mesma linha da empresa).
- O valor devolvido aparece como rendimento (ganho de capital se acima do custo proporcional) — vai em ficha específica.

**Erro típico que isso previne**: gap entre saldo 31/12 anterior e 31/12 atual sem explicação aparente, quando na verdade houve evento societário. P3 (reconciliação item-a-item) detecta; esta seção orienta o tratamento.

**Documentação obrigatória**: ata/contrato social da operação; informe da empresa sobre custo absorvido.

---

## 6. Códigos de Rendimentos — Fichas 5, 6 e 7

### Ficha 5 — Rendimentos Tributáveis Recebidos PF / Exterior (Carnê-Leão)

Tudo o que entrou via Carnê-Leão (aluguéis PF, exterior, autônomo). Importação direta do programa Carnê-Leão.

### Ficha 4 — Rendimentos Tributáveis Recebidos PJ

Salário CLT, pró-labore, aluguel PJ, resgate de PGBL tabela progressiva. IRRF retido aparece aqui também.

### Ficha 6 — Rendimentos Isentos e Não Tributáveis (códigos principais)

| Código | Descrição | Quando usar |
|--------|-----------|-------------|
| 09 | Lucros e dividendos recebidos | Dividendos de ações BR (2025: isentos) |
| 12 | Cadernetas de poupança, letras hipotecárias, LCA/LCI/CRA/CRI | Rendimentos de títulos isentos (Grupo 04 / Cód 03) E poupança |
| 13 | Capital das apólices de seguro / pecúlio | Indenizações de seguro/PGBL |
| 20 | Ganhos líquidos até R$ 20 mil/mês em ações (mercado à vista bolsa) | Quando vendas mensais ≤ R$ 20k, isentas |
| 26 | Outros rendimentos isentos | Restituições não tributáveis, indenizações trabalhistas, etc. |
| 99 | Outros | Variação cambial positiva em conta não remunerada exterior; lucros distribuídos por controlada já tributada em ano anterior; FII/FIAGRO que cumprem requisitos (>100 cotistas, bolsa, etc.); diversos outros |

### Ficha 7 — Rendimentos Sujeitos à Tributação Exclusiva/Definitiva

| Código | Descrição | Quando usar |
|--------|-----------|-------------|
| 06 | Rendimentos de aplicações financeiras | CDB, Tesouro, fundos sujeitos a come-cotas (Lei 14.754 fundos abertos), FI-Infra, fundos no resgate, etc. |
| 10 | Juros sobre Capital Próprio (JCP) | Dividendos tributados a 15% (ou 17,5% a partir de 2026) |
| 12 | Rendimentos de aplicações financeiras no exterior (Lei 14.754) | Bonds, fundos no exterior (não controlada), tributados a 15% na DAA |
| 13 | Lucros e dividendos do exterior (Lei 14.754) | Lucros de entidade controlada opaca, tributados a 15% anual |
| 99 | Outros | Resgate PGBL/VGBL tabela regressiva, ganhos líquidos com FIIs apurados via DARF, outros |

⚠ **Regra crítica**: rendimentos de aplicações com tributação exclusiva (Cód 06) já vêm líquidos do informe — o IR foi retido. Não somar IR novamente. Apenas declarar valor líquido recebido.

---

## 7. Códigos da Ficha 11 — Pagamentos Efetuados (dedutíveis)

| Código | Categoria | Cap/Limite |
|--------|-----------|------------|
| 10 | Médicos no Brasil | Sem cap (porém só efetivamente pago — descontar reembolso) |
| 11 | Médicos no exterior | Sem cap |
| 13 | Hospitais/clínicas/laboratórios | Sem cap |
| 16 | Aparelhos ortopédicos/próteses | Sem cap |
| 17 | Convênios/planos de saúde | Sem cap |
| 21 | Psicólogos | Sem cap |
| 24 | Fisioterapia/terapia ocupacional | Sem cap |
| 25 | Fonoaudiólogos/profissionais auxiliares | Sem cap |
| 26 | Dentistas | Sem cap |
| 36 | Previdência complementar (PGBL/FAPI) | 12% da base de cálculo |
| 50 | Pensão alimentícia judicial — PF | Sem cap (mas só valor REGULAR judicial) |
| 51 | Pensão alimentícia judicial — Exterior | Sem cap |
| 60 | Instrução com despesas até R$ 3.561,50 por pessoa (atualizar anualmente) | Cap individual |
| 71 | Administrador de imóveis (locação) | N/A — não é dedução, é informativo |
| 72 | Doações ao FIA/FUMCAB/etc. (incentivo fiscal) | Limites legais |
| 99 | Outros (advogados, sentenças judiciais, etc.) | Variável |

### Hierarquia de fonte para Pagamentos (P13 da Skill)

#### Saúde
1. **Extrato anual do plano de saúde** com reembolsos POR PRESTADOR — fonte primária.
2. **NFS-e municipal** — descobrir prestadores avulsos sem passar pelo plano.
3. **Pré-preenchida (Receita Saúde)** — apenas validação cruzada; vem incompleta.

**Netting correto**: Para cada prestador, valor dedutível = (Total pago) − (Reembolso específico do plano para esse prestador). NÃO usar % médio.

#### Educação
1. **Comprovante anual da escola** com listagem de mensalidades pagas.
2. **Extrato bancário** — cross-check.
3. **Pré-preenchida** — validação.

**Cap por dependente** (não familiar): aplicar limite anual individualmente. Excesso vira "Parcela Não Dedutível".

#### Pensão alimentícia
- **Sentença/acordo judicial** é fonte primária — só vale o que está homologado.
- Valor regular mensal acordado, X 12. Valores fora do acordo vão em Cód 99 ou ficam de fora.
- Alimentando NÃO é dependente — fica na Ficha 3 (Alimentandos).

---

## 8. Como interpretar os campos da pré-preenchida (DIRF → DAA)

A pré-preenchida é construída a partir das DIRFs enviadas por fontes pagadoras. Padrões conhecidos:

### Erros comuns que a pré-preenchida traz

| Sintoma | Causa | Correção |
|---------|-------|----------|
| CRI/CRA classificado como "Aplicação Financeira" (Cód 06 Ficha 7) | DIRF do banco confundiu natureza | Mover para Ficha 6, Cód 12 (isento) |
| Fundo aparece como sujeito a come-cotas mas tem alíquota 0% | DIRF do administrador usou template padrão | Verificar regulamento; FI-Infra com 85%+ ativos incentivados é Cód 06 mas SEM imposto retido |
| Bem 0,00 → 0,00 importado da declaração anterior | Pré-preenchida copia ano anterior cegamente | **REMOVER** (não declara bem zerado em dois anos consecutivos) |
| Valor desatualizado (informe traz valor novo, pré ficou no antigo) | Defasagem DIRF | Informe oficial sempre vence |
| Dois fundos parecidos virando uma linha só | Reconciliação automática agrupou CNPJs distintos | Separar por CNPJ na reconciliação item-a-item |
| Receita Saúde trouxe só parte dos médicos | Médicos sem emitir NFS-e ou plano que não declarou DIRF dentista | Extrato do plano + extrato bancário capturam o resto |
| Aporte de capital em offshore aparece como rendimento | Lei 14.754 — pré-preenchida mistura saldo bem com lucro | Aporte NÃO é renda; só eleva saldo do bem em 31/12 |

### Regra de ouro: INFORMES PRECEDEM A PRÉ-PREENCHIDA

Em QUALQUER divergência entre informe oficial e pré-preenchida, **o informe vence**. Pré-preenchida tem erros conhecidos e estruturais.

---

## 9. Fundos de Investimento — guia rápido por natureza

### Fundos abertos sujeitos a come-cotas (Lei 14.754)

- **Grupo 07, Código 01** na Ficha Bens.
- Come-cotas em maio e novembro (15% longo prazo, 20% curto prazo) — administrador recolhe automaticamente.
- Rendimentos líquidos vão em **Ficha 7, Cód 06**.
- A administradora é a fonte pagadora (informe vem do administrador).

### Fundos de ações (FIA, com >67% em ações)

- **Grupo 07, Código 04**.
- Não tem come-cotas. Imposto só no resgate (15%).
- Rendimentos no resgate → Ficha 7, Cód 06.

### FII / FIAGRO

- **Grupo 07, Código 03 (FII) / 02 (FIAGRO)**.
- Rendimentos distribuídos isentos se cumprirem requisitos (mais de 100 cotistas, bolsa, cotista PF com <10% etc.) → **Ficha 6, Cód 99**.
- Se NÃO cumprir requisitos → Ficha 7, Cód 06.
- **Alienação de cotas**: sempre tributada a 20% via DARF mensal. NÃO esquecer Demonstrativo de Apuração de Ganhos em Renda Variável.

### FI-Infra (Fundo de Investimento em Infraestrutura)

- **Grupo 07, Código 10**.
- Alíquota ZERO sobre rendimentos E ganhos de capital para PF (Lei 12.431).
- Rendimentos vão em **Ficha 7, Cód 06** com valor de imposto retido = 0 (ou Cód 99 conforme orientação do informe).
- ⚠ Atenção dois informes podem chegar do mesmo FI-Infra: um do administrador (rendimentos) e outro da corretora (ganhos de capital). Verificar CNPJs.

### FIP / FIDC entidade de investimento (Lei 14.754)

- **Grupo 07, Código 06**.
- Rendimentos a 15% no resgate ou na alienação em bolsa.
- Se fora de bolsa: regras de ganho de capital (15-22,5%).

### Fundos no exterior (Lei 14.754, não controlados)

- **Grupo 07, Código 99**.
- Tributação 15% na DAA quando recebidos.
- Custo de aquisição NÃO atualiza com valor de mercado — só com aportes/resgates.

---

## 10. Lei 14.754 — Ativos no Exterior (referência operacional)

### Os 4 componentes que se confundem (P9 da Skill)

| Componente | O que é | Onde declara | Tributação |
|------------|---------|--------------|------------|
| 1. Saldo do bem (controlada) | Custo histórico em BRL + aportes do ano | Bens — grupo/código da controlada | Não tributa em si |
| 2. Crédito de dividendos a receber | Lucro do ano apurado em BRL | Bens — mesmo grupo/código da controlada, linha separada (não há código específico) | 15% na DAA via Ficha 7 Cód 13 |
| 3. Aporte de capital no ano | Transferência do caixa do contribuinte para o bem (não é renda) | NÃO declara em rendimentos; aumenta o saldo do bem em 31/12 | Não tributa |
| 4. IR Lei 14.754 | 15% × lucro do ano | Integra o saldo IRPF do DARF anual | Somado ao IRPF normal |

**Erros comuns que essa estrutura previne**:
- Aporte tratado como rendimento (não é — é só transferência interna)
- DARF Lei 14.754 separado falso (é UM DARF só com saldo IRPF + Lei 14.754)
- Lucro 2024 já tributado sendo retributado em 2025 (não — só declara o ano em curso)

### Regime Opaco vs Transparente

| Aspecto | Opaco | Transparente |
|---------|-------|--------------|
| Quem declara | A entidade aparece em Bens; lucro vira crédito de dividendos a receber | Entidade não aparece; cada ativo subjacente é declarado como se PF detivesse direto |
| Tributação dos lucros | 15% anual automática sobre lucro contábil em 31/12 | Tributa cada ativo subjacente conforme sua natureza (aluguel→carnê-leão, ganhos→ganho de capital, juros→15%) |
| Padrão contábil para apuração | BRGAAP (se paraíso fiscal/regime privilegiado) ou IFRS (demais) | N/A |
| Compensação de prejuízos | Apenas com lucros futuros da MESMA entidade (não com outras controladas nem com ativos próprios da PF) | N/A |
| Variação cambial do principal | Continua regime caixa — tributa em alienação/redução de capital, alíquotas 15-22,5% ganho de capital | N/A |
| Variação cambial dos dividendos a receber | Não tem efeito (isenta) | N/A |
| Quando escolher | Padrão para controladas em paraíso fiscal sem renda ativa (>40% renda passiva) | Quando quer ver os ativos discriminados, e a entidade NÃO está em paraíso/com renda ativa > 60% |

**Opção é IRREVOGÁVEL e IRRETRATÁVEL** — feita na primeira DAA após constituição da entidade. Para entidades anteriores a 2024, foi feita na DAA 2024.

### Dedução de investimentos no Brasil (do lucro Lei 14.754)

Podem ser DEDUZIDOS do lucro da controlada tributável:
- (i) Lucros e dividendos de investidas que sejam PJ no Brasil
- (ii) Rendimentos e ganhos de capital de investimentos no Brasil **desde que tributados por IRRF ≥ 15%**

Isso reduz a base Lei 14.754. Documentar com a memória de cálculo da entidade.

### Conversão para BRL — quais PTAXs usar

| Evento | PTAX | Dia |
|--------|------|-----|
| Saldo conta corrente exterior em 31/12 | Venda fechamento | 31/12 do ano-base |
| Custo de aquisição original (bens/cotas/títulos) | Venda fechamento | Data de aquisição |
| Lucro contábil anual da controlada opaca (Lei 14.754) | Venda fechamento | Último dia útil de dezembro |
| Alienação, resgate, dividendos efetivamente recebidos | Venda fechamento | Dia do evento |
| Imposto pago no exterior (compensação) | Compra fechamento | Dia do pagamento do imposto estrangeiro |

⚠ Em caso de divergência entre Lei 9.250/95 (venda) e Perguntas e Respostas RFB 14.754 (compra), recomenda-se consulta a assessores. Padrão majoritário: venda.

### Trusts

- **Sempre transparente** para fins fiscais brasileiros.
- Trust REVOGÁVEL: declara o instituidor (enquanto vivo).
- Trust IRREVOGÁVEL: declara o beneficiário.
- Se houver underlying company embaixo do trust, ela é declarada como entidade controlada da PF (regime opaco ou transparente conforme regra).

### Variação cambial isenta — não esquecer Ficha 6 Cód 99

- Variação cambial POSITIVA de conta corrente não remunerada no exterior → **isenta** (Lei 14.754, art. 2º §3º).
- Declarar em **Ficha 6, Cód 99**, com CNPJ em branco e razão social da fonte estrangeira.
- Variação cambial dos dividendos a receber de controlada opaca → **isenta** ao serem efetivamente distribuídos.

---

## 11. Ganhos de capital e renda variável — guia operacional

### Apuração de Ganho de Capital (GCAP) — quando usar

Usar Programa **GCAP** quando alienar:
- Imóveis (residenciais ou não)
- Veículos
- Bens móveis > R$ 35.000 unitário
- Ações em mercado de balcão (não bolsa)
- Quotas de empresas (privadas)
- Bens/direitos no exterior (Lei 14.754, ganhos de capital)
- Redução de capital de controlada opaca (variação cambial do principal)
- Moeda estrangeira em espécie > USD 5.000/ano

**Alíquotas progressivas** (ganho de capital):

| Parcela do ganho | Alíquota |
|------------------|----------|
| Até R$ 5 milhões | 15% |
| R$ 5M a R$ 10M | 17,5% |
| R$ 10M a R$ 30M | 20% |
| Acima de R$ 30M | 22,5% |

**Pagamento**: DARF até o último dia útil do mês seguinte à alienação. Apuração via GCAP, exportação para DIRPF.

### Renda Variável — Demonstrativo (na DIRPF)

Usar a ficha **"Renda Variável → Operações Comuns / Day-Trade"** quando há:
- Alienação de ações no mercado à vista (bolsa)
- Alienação de ouro (ativo financeiro)
- Operações em mercados a termo, opções, futuros
- Operações em liquidação futura fora de bolsa

**Alíquotas**:
- Operações comuns: 15%
- Day-trade: 20%

**Isenção**: vendas de ações no mês ≤ R$ 20.000 (mercado à vista bolsa, conjunto de ações). Day-trade NÃO entra na isenção.

**Compensação de prejuízos**:
- Operações comuns: compensáveis com ganhos em qualquer operação (à vista, opções, futuro, termo), EXCETO day-trade. Sem limite temporal.
- Day-trade: só compensa com day-trade.

**FII/FIAGRO alienação**:
- Sempre 20% (não há isenção R$ 20k).
- Apuração mensal, DARF mensal.
- Demonstrativo separado: ficha "Operações em FII ou FIAGRO".

### IRRF de 0,005% ("dedo-duro")

- Retido pela corretora em todas as operações de bolsa.
- Pode ser compensado na DAA com:
  - Ganhos líquidos no mesmo ano (RV)
  - Ganho de capital em alienação de ações (mercado de balcão / venda particular)
- Se não compensar no ano, **perde o crédito** (não migra para o ano seguinte).

---

## 12. PGBL vs VGBL — onde declarar

| Plano | Ficha Bens | Pagamentos | Resgate (Tabela Regressiva) | Resgate (Tabela Progressiva) |
|-------|------------|------------|------------------------------|------------------------------|
| **PGBL** | NÃO declara | **Ficha 11, Cód 36** (limite 12% base cálculo) | Ficha 7, Cód 99 | Ficha 4 |
| **VGBL** | **Grupo 99, Cód 06** | NÃO declara como dedução | Ficha 7, Cód 99 | Ficha 4 |

**Parcela não dedutível (PGBL)**:
- O que ultrapassar 12% da base de cálculo (rendimentos tributáveis – isentos – exclusivos)
- OU 100% do valor pago, se o contribuinte NÃO pagou previdência social (RGPS ou RPPS)

**Tabela regressiva** premia prazo:
- Até 2 anos: 35%
- 2-4: 30%
- 4-6: 25%
- 6-8: 20%
- 8-10: 15%
- 10+: 10%

---

## 13. Aluguéis — fluxo padrão

### Aluguel recebido de PF (ou exterior)
- Apurar mensalmente via **Carnê-Leão** (programa).
- Importar para DIRPF — Ficha 5.
- IR é antecipação; compensa no ajuste anual.
- **Valores que NÃO são aluguel**: IPTU, condomínio, taxa de cobrança, despesas com administração, aluguel pago em sublocação.
- **Valores que SÃO aluguel**: multas, juros, benfeitorias do locatário não reembolsadas, luvas, indenização por rescisão.

### Aluguel recebido de PJ
- PJ retém IR na fonte e gera DIRF.
- DIRPF: **Ficha 4** — importar arquivo da fonte pagadora.

### Pagamento ao administrador de imóveis
- **Ficha 11, Cód 71**. Informativo (não é dedução).

### Pensão alimentícia — regime CAIXA (ver P18)

- **Ficha 11, Cód 30 (judicial)** ou **Cód 33 (escritura pública)**.
- **Dedutível APENAS no ano em que foi efetivamente paga**, não no ano em que foi acordada/decretada.
- Atrasos: pensão referente a 2024 paga em 2025 entra na declaração 2026 (ano-cal 2025), não na de 2025.
- Se houve ano sem pagamento (mesmo com decisão judicial vigente): nada a deduzir; cláusula judicial sozinha não gera dedução.
- **Documentação**: comprovantes de transferência/depósito por mês; cópia da decisão judicial.

---

## 14. Educação — cuidados práticos

### O que ENTRA no cap educação (~R$ 3.561,50/pessoa/ano)
- Educação infantil, ensino fundamental e médio
- Ensino superior (graduação)
- Pós-graduação **lato sensu**
- Ensino técnico de 2º grau

### O que NÃO entra
- Cursos livres, idiomas, esportes, artes (não dedutível)
- Material didático, uniforme, transporte
- Pós-graduação **stricto sensu** (mestrado/doutorado) — alguns aceitam, outros não, consultar Manual RFB do exercício

### Excedente do cap
- O que ultrapassar o cap → "Parcela Não Dedutível" no PGD.
- NÃO ignorar — declarar valor total pago, deixar o PGD computar a Não Dedutível.

---

## 15. Saúde — netting correto

### Fluxo padrão

1. Listar TODOS os prestadores que receberam pagamento (extrato do plano de saúde + extrato bancário + Receita Saúde).
2. Para cada prestador:
   - Valor BRUTO pago (do bolso do contribuinte)
   - Reembolso ESPECÍFICO do plano para esse prestador
   - Valor DEDUTÍVEL = Bruto − Reembolso
3. Lançar uma linha por prestador na Ficha 11, com código apropriado (10 médico, 13 hospital, 17 plano, 21 psicólogo, 24 fisioterapia, 26 dentista).

### Erros comuns

- **Calcular "Parc. Não Dedutível" por % médio**: errado. Cada reembolso é específico por prestador. Não usar média.
- **Esquecer mensalidade do plano**: o valor pago à operadora de saúde (mensalidade) é totalmente dedutível em Cód 17 — separado dos consultórios.
- **Receita Saúde como única fonte**: vem incompleta. Sempre cruzar com extrato do plano + bancário.

---

## 16. Cheque de consistência patrimonial (P5)

### Identidade básica

```
ΔPatrimônio (Bens 31/12 ano-base − Bens 31/12 ano anterior)
  =
Renda total (tributáveis + isentos + exclusivos + ajustes do ano)
  −
Saídas em caixa do ano (consumo + impostos pagos + transferências definitivas)
```

### Threshold

- Gap < 0,1% do patrimônio: OK (arredondamento)
- 0,1% a 1%: investigar moderadamente
- > 1%: erro material — investigar até resolver

### Pontos sutis

- **Saúde e educação** já estão dentro do "consumo total" — NÃO subtrair como linha separada (evitar contar 2x).
- **PGBL** valoriza no ano, mas não entra em Bens nem em Rendimentos — adicionar ao patrimônio real informalmente.
- **VGBL**: valor declarado em Bens é o saldo total (custo + rendimento). A valorização não vai em Rendimentos (só no resgate). No cheque, considerar Δsaldo VGBL como parte do ΔPatrimônio.
- **FMP-FGTS** lastreado em FGTS: NÃO declara em Bens.
- **Sub-ativos de fundos exclusivos**: declara apenas o fundo agregado; sub-ativos não vão em Bens.
- **Aporte em controlada offshore (Lei 14.754)**: é transferência (caixa → bem). Não muda patrimônio total. Só reorganiza.
- **Crédito de dividendos a receber (Lei 14.754)**: novo bem criado por lucro do ano — esse SIM aumenta patrimônio (e é tributado a 15%).

---

## 17. Padrões de erro materiais — tabela diagnóstica

| Sintoma | Causa provável | Princípio que previne |
|---------|----------------|------------------------|
| CRI/CRA classificado errado (Cód 06 quando é Cód 12) | Pré-preenchida incorreta | P2 + P14 |
| Rendimento líquido inflado por fundo | Custodiante errou; memória do fundo deve prevalecer | P2 |
| Bem 0,00 → 0,00 mantido | Pré-preenchida importou; deve REMOVER | P11 + P14 |
| Aporte offshore tratado como renda | Confusão entre saldo do bem e crédito de dividendos | P9 |
| Cap educação não aplicado | Mensalidade integral declarada | P13 + Manual RFB |
| Netting saúde por % médio | Reembolso específico não buscado | P13 |
| FMP-FGTS declarado | Tentou declarar lastreado em FGTS | P11 |
| Sub-ativos de fundo exclusivo virando linhas | Cada sub-ativo em Bens | P11 |
| Lei 14.754 DARF separado falso | "Inventou" dois DARFs onde havia um | P12 |
| Stock grant tratado errado | Custo, tipo de outorga, momento de tributação | P8 |
| Variação cambial isenta sumindo | Não declarou em Ficha 6 Cód 99 | Lei 14.754 |
| Bens declarados a valor de mercado | Confusão custo histórico × mercado | Regra geral IRPF |
| Dependente +24 anos | Não removeu após fim da graduação | Regra dependentes |
| Numeração PGD perdida em sessão | Trabalho descrito por declaração anterior | P7 |
| PTAX como placeholder | Não buscou valor oficial | P6 |
| Saúde/educação contadas 2x no cheque | Subtraiu como linha separada | Fórmula consistência |

---

## 18. Quando consultar fontes externas (apesar deste manual ser autossuficiente)

| Situação | Onde buscar |
|----------|-------------|
| Mudança de lei do exercício (cap dependente atualizado, faixas IRPF, novas regras) | Manual RFB do exercício corrente (gov.br/Receita) — apenas as seções que mudaram |
| Espólio (inicial, intermediária, final) | Contador profissional |
| Atividade rural extensiva | Contador profissional |
| Mudança de residência fiscal | Contador profissional |
| Stock grants / RSU / Matching | Departamento jurídico / RH da empresa POR ESCRITO (P8) |
| Variação rara de Lei 14.754 (estruturas complexas com indiretas) | Advogado tributarista |
| Trust com estrutura inusual | Advogado tributarista |
| Doação significativa / herança | Inventariante + Manual RFB |
| Restituição negada / malha fina | Receita Federal diretamente |

Para tudo o mais — códigos, fichas, padrões de erro, hierarquia de fontes, regras gerais — este manual basta.

---

## 19. Glossário operacional rápido

- **DAA**: Declaração de Ajuste Anual (= DIRPF do exercício)
- **PGD**: Programa Gerador da Declaração (instalado localmente)
- **DIRF**: Declaração do Imposto Retido na Fonte (enviada pela fonte pagadora à RFB, alimenta a pré-preenchida)
- **DARF**: Documento de Arrecadação Federal (guia de imposto a pagar)
- **GCAP**: Programa de Apuração de Ganho de Capital
- **Carnê-Leão**: sistema de tributação mensal para rendimentos de PF / exterior / aluguel PF
- **Come-cotas**: tributação automática em maio/novembro de fundos abertos (15% LP, 20% CP) — reduz quantidade de cotas
- **Dedo-duro**: IRRF de 0,005% (op. comuns) ou 1% (day-trade) em bolsa
- **PTAX**: cotação oficial do BCB usada para conversão de moeda estrangeira (venda no fechamento, em geral)
- **Pré-preenchida**: DIRPF parcialmente preenchida pela RFB a partir das DIRFs — NUNCA source of truth (P14)
- **Source of truth**: hierarquia de fontes (P2) — consolidador > memória do fundo > informe oficial > pré-preenchida
- **Bem com usufruto**: novidade IRPF 2026 — nu-proprietário marca campo; usufrutuário declara rendimentos
