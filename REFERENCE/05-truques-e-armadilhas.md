---
data: AAAA-MM-DD
finalidade: insights TÁTICOS destilados de erros materiais reais — padrões concretos a aplicar (diferente de 02-licoes-aprendidas.md, que é sobre princípios P1-P17)
---

# Truques e Armadilhas — IRPF na Prática

> Insights táticos destilados de erros materiais reais. Diferente de princípios abstratos (ver [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md)), são padrões CONCRETOS a aplicar durante a execução. Cada truque/armadilha corresponde a um erro evitável ou a uma alavanca de eficiência.

---

## TRUQUES de eficiência

### Truque 1 — Pré-preenchida como DETECTOR, não BASE

A pré-preenchida da RFB **não é fonte de verdade**. Ela tem padrões conhecidos de erro:
- Classifica errado (ex.: CRI como Cód 06 quando o informe oficial diz Cód 12)
- Traz valores desatualizados (saldos de bens não cruzados com data 31/12)
- Omite bens novos do ano-base
- Duplica entradas (mesmo papel em duas custódias diferentes)
- Importa bens "fantasma" do exercício anterior

**Use a pré-preenchida APENAS como**:
1. **Checklist** de "fontes pagadoras que devo coletar informe oficial"
2. **Validação cruzada** (item da pré × informe oficial — se diverge, investigar)
3. **Atalho operacional** para evitar digitar tudo do zero (identificação, dependentes, dados cadastrais)

**NUNCA como** source of truth para valores monetários ou classificações.

Ver Princípio P2 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md).

---

### Truque 2 — Hierarquia de fontes em divergência

Quando 2+ fontes discordam, prevalece a **fonte mais próxima do fato**:

1. **Family office / consolidador** (visão total — tem patrimônio + saídas + impostos consolidados)
2. **Memória de cálculo do administrador do fundo** (autoridade contábil sobre rendimento/distribuição)
3. **Informe oficial do custodiante** (banco, corretora)
4. **Pré-preenchida da RFB**

Exemplo prático: para distribuição de FIP/FIA, a memória de cálculo do administrador vence o informe do custodiante (que pode ter erro de cálculo sobre valor distribuído).

---

### Truque 3 — Netting de plano de saúde por PRESTADOR (não % médio)

Cada prestador médico/odontológico tem um valor cobrado e um valor reembolsado pelo plano de saúde — específicos a esse prestador, não um % médio agregado.

**Estrutura por linha na Ficha Pagamentos Efetuados**:
- Prestador (nome, CPF/CNPJ)
- Valor cobrado (na nota fiscal)
- Valor reembolsado pelo plano
- **Dedutível = cobrado − reembolsado** (vai em Valor pago; reembolsado vai em Parc. não dedutível)

**Erro a evitar**: calcular "70% reembolso × valor total cobrado" como atalho. Cada prestador tem cobertura própria — o cálculo agregado superestima ou subestima.

---

### Truque 4 — Tabela mestra "linha PGD ↔ bem ↔ informe origem"

Ao abrir o PGD pela primeira vez (após importar pré-preenchida), o programa atribui um número de Item INTERNO a cada bem. Esta numeração pode diferir da declaração do ano anterior.

**Capturar essa numeração IMEDIATAMENTE** em uma tabela mestra:

| Item PGD | Bem (discriminação curta) | Grupo/Cód | Informe-origem |
|---:|---|---|---|
| 1 | Apto Endereço X | 01/11 | Escritura + IPTU |
| 2 | Veículo Y placa ABCD-1234 | 02/01 | CRLV |
| ... | ... | ... | ... |

Essa tabela vira o ID de trabalho durante todo o ciclo. Ver P7 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md).

---

### Truque 5 — Bens 0→0 (fantasmas) saem da declaração

Bens com saldo `0,00` em 31/12 do ano anterior E em 31/12 do ano-base não trazem informação. **Excluir antes de submeter.** A pré-preenchida frequentemente importa esses fantasmas (vieram do exercício anterior e nunca foram limpos).

**Atenção**: bens com saldo > 0,00 em 31/12 ANO-1 e 0,00 em 31/12 ANO-base SÃO informativos (sinalizam baixa/venda/transferência) — manter com discriminação explicando.

---

### Truque 6 — Decisões irrevogáveis vs ajustáveis por ciclo

**IRREVOGÁVEIS** (registrar uma vez, não mudar entre ciclos):
- Lei 14.754: regime opaco vs transparência fiscal (uma vez optado, não volta)
- Tratamento dependente vs alimentando (segue a realidade familiar)
- Atribuição de bens compartilhados (ex.: imóvel com cônjuge — 50/50 ou 100/0)

**POR CICLO** (revisar a cada ano):
- Modelo completa vs simplificada (depende das deduções do ano)
- Quota única vs parcelado (depende do fluxo de caixa)
- PIX vs conta bancária para restituição
- Lote de restituição priorizado (pré + PIX maximiza)

Registrar decisões em arquivo permanente da KB pessoal (ex.: `wiki/decisoes.md` em vault local) para reaproveitar entre ciclos.

---

### Truque 7 — Cheque de consistência patrimonial DESDE O INÍCIO

Não esperar terminar tudo para validar. Aplicar continuamente:

```
ΔPatrimônio (Bens31/12-final − Bens31/12-inicial) − ΔDívidas
  =
Renda total (tributável + isenta + exclusiva)
  −
Saídas em caixa (impostos + consumo + deduções pagas)
```

**Thresholds**:
- Gap < 0,1% do patrimônio: OK
- Gap 0,1-1%: investigar moderadamente
- Gap > 1%: erro material — investigar até resolver

Ver P5 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md).

---

### Truque 8 — Ordem de coleta de informes: consolidador primeiro

Solicitar primeiro o **relatório anual do consolidador** (patrimônio + gastos + impostos consolidados). Só depois ir buscar informes individuais — eles servem para validar e detalhar, não como ponto de partida.

Trabalhar do consolidador para fora (top-down) é muito mais eficiente que tentar reconstruir o todo a partir das partes (bottom-up).

---

### Truque 9 — Modelo Completa quase sempre vence quando há PGBL ou dependentes/alimentandos

Quando há contribuição PGBL relevante (limite 12% da renda tributável bruta) OU dependentes/alimentandos com despesas, o Modelo Completa quase sempre supera o Desconto Simplificado.

**Atalho de decisão**:
- PGBL contribuído no ano > teto do desconto simplificado? → Completa
- Despesas dedutíveis somadas > teto do desconto simplificado? → Completa
- Nenhum dos dois? → o PGD calcula automaticamente e mostra qual é melhor (botão Comparativo)

Não gastar tempo agonizando — o PGD compara as duas opções em paralelo.

---

### Truque 10 — Pré-preenchida + PIX (chave CPF) maximiza velocidade da restituição

A RFB usa critérios de priorização para pagamento da restituição:
1. ≥ 80 anos
2. ≥ 60 anos / deficientes / doença grave
3. Magistério
4. **Pré-preenchida + PIX (chave CPF)**
5. Pré-preenchida OU PIX
6. Demais

Se você não se enquadra nas prioridades 1-3, garantir que a pré-preenchida foi usada (mesmo que apenas como apoio) E que o PIX está marcado com chave CPF eleva você ao 4º lote.

---

### Truque 11 — Salvar `.DEC` ao final de cada fase

O PGD permite "Gravar Cópia" (Ferramentas → Gravar Cópia). Use-o para salvar snapshot ao final de cada fase do ciclo:

- `IRPF-<ano>-pos-import-DDMMM.DEC` (após importar pré + ano anterior)
- `IRPF-<ano>-pos-bens-DDMMM.DEC` (após terminar Ficha 14)
- `IRPF-<ano>-pos-revisao-DDMMM.DEC` (após revisão final)
- `IRPF-<ano>-FINAL-DDMMM.DEC` (transmitida)

Se algo der errado, você volta ao snapshot anterior sem perder horas de trabalho.

---

## ARMADILHAS comuns

### Armadilha 1 — Custo histórico vs valor de mercado

Bens vão na Ficha 14 pelo **CUSTO de aquisição** (em BRL), NÃO valor de mercado.

Family office, custodiantes e relatórios gerenciais costumam reportar valor de mercado para análise patrimonial — **não copiar direto para a Ficha 14**.

Exceções legítimas a custo histórico:
- Atualização por benfeitorias comprovadas (acrescenta ao custo)
- Reavaliação por sucessão (espólio com partilha)
- Bens incorporados ao capital (valor da AGE)

Demais ativos: manter custo histórico até alienação.

---

### Armadilha 2 — Aporte de capital tratado como rendimento (Lei 14.754)

Aporte do PF na sua controlada offshore (Team / LLC / sociedade no exterior) **NÃO é renda**. É movimentação patrimonial.

**ERRADO**: preencher o campo "Aplicação Financeira" do bem com o valor do aporte (inflaria a base de cálculo Lei 14.754 incorretamente).

**CORRETO**: o aporte eleva apenas o saldo do bem na linha "Situação em 31/12". O campo "Aplicação Financeira" se refere a rendimentos auferidos no ano, não a aportes.

Ver P9 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md).

---

### Armadilha 3 — Sub-ativos de fundo exclusivo declarados individualmente

Se você tem um **Fundo Exclusivo** (FIF Classe, fundo de investimento com cotista único), declara o **FUNDO AGREGADO** (uma linha na Ficha 14).

**ERRADO**: declarar os sub-ativos individualmente (cada FIP, FIA, FIDC dentro do FIF) como bens separados.

**CORRETO**: o fundo exclusivo é a unidade fiscal. Os sub-ativos são da carteira do fundo, não seus diretamente.

---

### Armadilha 4 — FGTS / FMP-FGTS declarado em Bens

**FGTS NÃO vai na Ficha Bens.** É verba trabalhista isenta de declaração patrimonial direta.

**FMP-FGTS** (Fundos Mútuos de Privatização lastreados em FGTS — ex.: Vale e Petrobras nos anos 2000) também NÃO vai. Segue regra do FGTS.

Saques de FGTS são informados em Rendimentos Isentos (código aplicável conforme natureza do saque — rescisão, doença grave, idade, etc.).

---

### Armadilha 5 — Lei 14.754 (CVM 175) vs regime tradicional — códigos confusos

Para fundos sob CVM 175 (estrutura "Resp Limitada", vigente desde 2024) com tributação Lei 14.754, os códigos do **Grupo 07 — Fundos** da Ficha 14 são diferentes:

| Cód | Descrição (validar contra Manual RFB do exercício) |
|----:|---|
| 04 | FIA Lei 14.754 |
| 07 | FIP Entidade de Investimento Lei 14.754 |
| 14 | Come-cotas Lei 14.754 |
| 15 | FIA Entidade de Investimento Lei 14.754 |
| 99 | **EXCLUSIVO para fundos NO EXTERIOR** — NÃO usar para fundos brasileiros sob nova estrutura |

**Erro comum**: usar Cód 99 do Grupo 07 para um FIP brasileiro sob CVM 175. Errado — usar Cód 07 ou 15.

Sempre validar contra o Manual RFB do exercício corrente (os códigos podem mudar).

---

### Armadilha 6 — Cap de educação por pessoa, não por família

Cada pessoa (titular + cada dependente + cada alimentando) tem um cap próprio de dedução com despesas de instrução.

**ERRADO**: somar todas as despesas educacionais da família em uma única linha sob o titular.

**CORRETO**: separar por pessoa (cada um na sua linha de Pagamentos Efetuados, com sua "atribuição" — Titular / Dependente / Alimentando).

Se uma pessoa só tem despesa educacional de R$ 2.000 e outra tem R$ 8.000, e o cap individual é ~R$ 3.500, o agregado dedutível é R$ 2.000 + R$ 3.500 = R$ 5.500. Não R$ 7.000 (se somasse e batesse no cap × 2 errado).

---

### Armadilha 7 — Stock grants com tratamento "padrão"

Não existe tratamento fiscal padrão único para RSU/Matching/ESOP/PSU/Phantom Stock. Cada empresa pode estruturar o programa de forma diferente, com efeitos tributários distintos.

**Erros comuns**:
- Tratar RSU como bonificação (isento) quando na verdade é remuneração tributável no vesting
- Tratar Matching como compra a custo de mercado (não — o Matching é parte do programa)
- Esquecer de declarar opções não exercidas (Phantom Stock)

**Sempre pedir orientação POR ESCRITO ao departamento jurídico/RH da empresa ANTES de declarar.** Documentar a resposta. Ver P8 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md).

---

### Armadilha 8 — Pensão alimentícia em Ficha 11

Pensão alimentícia **JUDICIAL** (decisão judicial, acordo homologado judicialmente ou escritura pública) NÃO vai na Ficha Pagamentos Efetuados Cód 30.

Vai em **ficha SEPARADA**: "Pagamentos a Alimentandos" (ou nome equivalente conforme exercício — confirmar no Manual RFB).

A Ficha Pagamentos Efetuados é para outros pagamentos dedutíveis (médicos, educação, advogados, PGBL, etc.).

A pensão informal/mesada não declarada em juízo NÃO é dedutível — não tem onde lançar.

---

### Armadilha 9 — Confiar no número do informe do custodiante sem checar com memória de cálculo do administrador

Informes de bancos custodiantes podem ter erros materiais em fundos com distribuição/resgate complexos.

**Padrão de risco**: para FIP, FIA, FIDC com distribuição no ano, sempre solicitar **memória de cálculo do administrador** (não só o informe do custodiante).

A memória de cálculo do administrador é a autoridade contábil. O informe do custodiante é uma transcrição (que pode ter erro de captura).

---

### Armadilha 10 — PGBL fora do patrimônio total

PGBL e VGBL **não vão na Ficha 14 Bens** (são contratos de previdência, não bens).

PGBL aparece como:
- **Dedução** (Ficha Pagamentos Efetuados Cód 36 — quando contribuiu no ano, limite 12% renda tributável)
- **Rendimento tributável** (na hora do resgate/aposentadoria, alíquota da tabela progressiva OU regressiva conforme opção)

**MAS** o PGBL **faz parte do patrimônio real**. No cheque de consistência patrimonial:
- A contribuição do ano sai do caixa → reduz patrimônio "em caixa"
- O saldo do PGBL valoriza ao longo do ano → não entra como renda anual
- Se o saldo PGBL é material, considerar na conciliação ΔPatrimônio mesmo que não esteja na Ficha 14

VGBL similar: não dedutível na contribuição, mas tributação só sobre o RENDIMENTO no resgate.

---

### Armadilha 11 — Variação cambial não-tributável (conta corrente não remunerada no exterior)

Conta corrente sem remuneração no exterior (depósito à vista, conta-pagamento) tem regra específica sob Lei 14.754:

- **Variação cambial positiva é ISENTA** (Lei 14.754 art. 2º §3º)
- Declarar a variação cambial em **Rendimentos Isentos e Não Tributáveis**, código aplicável (geralmente Cód 99 "Outros")
- Manter campo "CNPJ da fonte pagadora" **em branco** (ativo offshore — não há fonte BR)
- Saldo do bem na Ficha 14 converte-se pela **PTAX venda 31/12**

Conta corrente **remunerada** (rendimento positivo) entra no regime Lei 14.754 normal (15% sobre rendimentos no regime caixa).

---

### Armadilha 12 — PTAX: compra vs venda — qual usar para cada coisa?

Regra geral (Lei 14.754 + Lei 9.250 — validar contra Manual RFB do exercício):

| Item | PTAX | Data |
|---|---|---|
| Saldo de bem no exterior em 31/12 | **Venda** | 31/12 do ano-base |
| Lucro contábil anual de controlada offshore | **Venda** | Último dia útil de dezembro |
| Distribuição / redução de capital de controlada | **Venda** | Dia do evento |
| Imposto pago no exterior pela controlada | **Compra** | Dia do pagamento estrangeiro |
| Custo de aquisição de ativo no exterior | **Venda** (Lei 9.250) — mas Perguntão RFB cita **Compra**; consultar fonte oficial | Dia da aquisição |

Divergência entre Lei 9.250 e Perguntão sobre custo de aquisição: registrar a decisão (qual PTAX usou) e consultar assessor fiscal para casos materiais.

---

### Armadilha 13 — Confundir Lei 14.754 com tributação regular do exterior

Antes da Lei 14.754 (2024), rendimentos do exterior eram tributados pela tabela progressiva mensal via Carnê-Leão.

Depois da Lei 14.754:
- **Aplicações financeiras diretas no exterior**: regime caixa, 15% (não mais Carnê-Leão)
- **Entidades controladas no exterior (offshore CFC)**: regime anual, 15% sobre lucros apurados em 31/12 (independente de distribuição)
- **Trusts**: rendimentos tratados como recebidos pelo instituidor/beneficiário conforme IN

Não usar Carnê-Leão para aplicações financeiras no exterior pós-2024 (regime mudou).

---

### Armadilha 14 — Compensação de perdas entre regimes diferentes

Perdas de **operações comuns** (swing-trade) só compensam ganhos de **operações comuns**.
Perdas de **day-trade** só compensam ganhos de **day-trade**.
Perdas de **FII/Fiagro** só compensam ganhos de **FII/Fiagro**.

**Não há compensação cruzada entre regimes.** Manter controle separado por regime no histórico do contribuinte (ano a ano, sem prazo de validade).

Lei 14.754: perdas de aplicação direta no exterior podem compensar lucros de controlada no MESMO período (regra específica da Lei).

---

### Armadilha 15 — Discriminação do bem sem informação suficiente

O campo "Discriminação" da Ficha 14 é texto livre (com limite de caracteres, varia por exercício).

**Mínimo informativo** por tipo de bem:

- **Imóvel**: endereço completo (logradouro, número, complemento, bairro, cidade, UF, CEP), matrícula RGI, % de propriedade, data de aquisição, valor original
- **Veículo**: marca, modelo, placa, ano, Renavam
- **Ação**: ticker, quantidade, custódia, % do capital se relevante
- **Fundo**: nome completo, CNPJ, administrador, custódia, número de cotas
- **Conta no exterior**: instituição, país, número (mascarado se desejar), tipo
- **Controlada offshore**: razão social, país, % participação, data constituição

Discriminação vaga ("apartamento") pode gerar warning no PGD e suspeita em malha fina.

---

## Checklist de "vai dar errado" — sintomas que devem ACENDER ALERTA imediato

Quando algum destes sintomas aparecer durante a execução, parar e investigar antes de prosseguir:

- [ ] Gap de consistência patrimonial > 1% do patrimônio total
- [ ] Pré-preenchida classifica fundo com Cód estranho (verificar contra informe oficial)
- [ ] Custodiante traz "rendimento líquido" muito acima do esperado (suspeitar de erro — pedir memória de cálculo do administrador)
- [ ] Bem com saldo em moeda estrangeira sem PTAX aplicado / sem indicação de PTAX usada
- [ ] Informe consolidado de banco grande sem todos os papéis (informe incompleto — solicitar versão atualizada)
- [ ] Discriminação com nome de fundo DIFERENTE entre pré e informe (typo do PGD ou troca de fundo)
- [ ] CNPJs diferentes para "mesmo" fundo entre pré e informe (são fundos parecidos com nomes similares)
- [ ] Saldo 31/12 do ano-base IDÊNTICO ao saldo do ano anterior em bens com movimento esperado
- [ ] Dependente sem CPF (RFB exige CPF para todos os dependentes, qualquer idade)
- [ ] Pensão alimentícia lançada em Ficha Pagamentos Cód 30 (deveria estar em ficha separada)
- [ ] Aporte em controlada offshore lançado no campo "Aplicação Financeira" do bem
- [ ] PIX configurado com chave que não é o CPF do titular
- [ ] PGBL contribuído > 12% da renda tributável bruta (cap excedido — parte é não dedutível)
- [ ] Vara cível com formato estranho (ponto extra, abreviação inconsistente)
- [ ] Processo judicial CNJ sem `-DD` (dígitos verificadores) após o número-base

---

## Páginas vinculadas

- [`00-plano-mestre.md`](00-plano-mestre.md) — playbook de 10 fases
- [`01-codigos-fichas-irpf.md`](01-codigos-fichas-irpf.md) — códigos das fichas
- [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md) — 17 princípios P1-P17 (este arquivo complementa, não substitui)
- [`03-glossario.md`](03-glossario.md) — termos
- [`04-pgd-knowledge-base.md`](04-pgd-knowledge-base.md) — telas e campos do PGD
- [`06-fontes-oficiais.md`](06-fontes-oficiais.md) — onde buscar quando há dúvida
