---
data: AAAA-MM-DD
status: rascunho — plano-mestre destilado de execução real de IRPF complexo
hubs: [decisoes, bens, rendimentos, deducoes, offshore, previdencia]
referencia: destilação sanitizada de um ciclo IRPF Tipo C executado com gap final < 0,1% do patrimônio
---

# Plano Mestre — IRPF Anual à Prova de Bala

> **Propósito**: este é o playbook para qualquer ciclo IRPF futuro. Foi destilado da execução real de um ciclo IRPF complexo (Tipo C, com offshore, family office, fundos exclusivos, stock grants), com base em 17 erros materiais cometidos durante esse ciclo. O objetivo é evitar repetir esses erros.
>
> **A maioria dos princípios é UNIVERSAL** (aplica a qualquer perfil — S simples, M médio, ou C complexo). Princípios marcados 🟡 são OPCIONAIS e só se aplicam a perfis com a situação relevante (offshore, family office, stock grants).

---

## 0. Princípios fundamentais (LIÇÕES APRENDIDAS — não negociáveis)

### P1 — Family Office é a FONTE PRIMÁRIA de verdade 🟡 OPCIONAL

> **Aplica apenas se** o usuário tem family office, contador ou consolidador financeiro.

O family office (ou consolidador equivalente) tem visão total do patrimônio (Brasil + exterior) e captura todas as saídas. **Quando há discrepância entre o consolidador e um informe individual, investigar até resolver.** Não assumir que informe individual está certo.

Erro típico do ciclo de referência: só recorremos ao consolidador no final — perdemos semanas tentando reconciliar com informes individuais que tinham erros.

**Para perfis Tipo S/M sem consolidador**: pular. A fonte primária passa a ser o informe oficial do custodiante (P2).

### P2 — Hierarquia de fontes da verdade (em ordem decrescente) 🟢 UNIVERSAL

1. **Relatório de consolidador / family office** (visão total — primária) — só se houver
2. **Memória de cálculo do fundo/administrador** (para fundos com distribuição/resgate no ano) — só se houver fundos
3. **Informe oficial do custodiante** (banco, corretora — sempre presente)
4. **Pré-preenchida da Receita** (apenas como suporte, NUNCA confiar cegamente)

**REGRA CENTRAL**: informe oficial PRECEDE pré-preenchida. Em qualquer divergência, INFORME VENCE.

**Casos típicos resolvidos pela hierarquia**:
- FIP com distribuição no ano: informe do custodiante traz R$ 5M (inflado); memória de cálculo do administrador traz R$ 2,3M (correto). Vence memória do administrador.
- CRI classificado como Cód 06 na pré: informe oficial do banco diz Cód 12. Vence informe.
- Saldo de banco digital: seção "Rendimentos" do informe diz zero, mas seção "Bens e Direitos" diz R$ 7.600,89. Vence "Bens e Direitos".

### P3 — Reconciliação ITEM A ITEM, nunca agregada 🟢 UNIVERSAL

Reconciliação por totais agregados esconde erros materiais. Erros típicos só aparecem na auditoria linha-a-linha: CRI com código fiscal errado, FIP com valor inflado pelo custodiante, fundos com nomes parecidos mas CNPJs diferentes.

**Regra**: cada bem da pré-preenchida e cada bem do informe oficial recebe linha própria na tabela de reconciliação. Conferir nome, CNPJ, valor, classificação.

**Mesmo em perfil Tipo S** com 4-5 bens: vale o princípio.

### P4 — Parse EXAUSTIVO de TODOS os informes no início, não em demanda 🟢 UNIVERSAL

Ler 100% dos PDFs/CSVs em `documents/<ano>/` na Etapa 1.3. Não esperar precisar.

Erros típicos quando se faz parse parcial / em demanda:
- LCA / CDB / Tesouro Direto novo do ano só descoberto na revisão final
- FIP novo (aplicação no ano) não detectado
- Bem em conta de pagamento pequena (Magie, PicPay, C6) esquecido
- Informe de administrador de fundo encontrado tarde — alterou cálculo de várias linhas

Para perfil Tipo S: pode ser apenas 3-5 informes. Ainda assim, ler TODOS antes de preencher.

### P5 — Cheque de consistência patrimonial DESDE O INÍCIO 🟢 UNIVERSAL

O cheque de consistência (Δ Patrimônio = Renda − Saídas) deve ser feito continuamente, não no final. Detecta erros materiais cedo (em dias, não semanas).

**Threshold de alerta**:
- Gap < 0,1% do patrimônio: OK
- Gap 0,1-1%: investigar moderadamente
- Gap > 1%: erro material, investigar até resolver

**Para perfil Tipo S**: salário líquido + IRRF do ano − gastos estimados ≈ ΔPatrimônio entre 31/12 anterior e 31/12 atual.

### P6 — Índices oficiais e calendário RFB no checklist explícito desde o dia 1 🟢 UNIVERSAL

Erro típico: usar PTAX como placeholder por meses e só corrigir no final. Item invisível no checklist.

**Buscar de cara** (universais):
- Tabela progressiva IRPF do exercício
- Tabela dependentes (consultar Manual RFB do exercício)
- Cap educação (consultar Manual RFB do exercício)
- Limite PGBL (12% renda tributável)
- IPCA, IGP-M acumulados (para validar valorizações)
- Datas: prazo entrega, vencimento DARFs

**Buscar adicional para perfis com exterior** (🟡):
- PTAX 31/12 venda do ano-base (BCB Sisbacen)

### P7 — Tabela mestra "linha PGD ↔ bem ↔ informe origem" ANTES de abrir o programa 🟢 UNIVERSAL

Erro típico: trabalhar com a numeração da declaração anterior, abrir o PGD e descobrir que a numeração interna mudou. Resultado: re-trabalho para mapear.

**Regra**: ao abrir o PGD pela primeira vez (após importar pré-preenchida), capturar a numeração interna e fixar como ID dos bens em todo o ciclo.

Para perfil Tipo S com 4-5 bens: tabela de 5 linhas, mas vale o princípio.

### P8 — RSU, Matching, Stock Grants: documentação ANTES do preenchimento 🟡 OPCIONAL

> **Aplica apenas se** houver stock grants (RSU, Matching, ESOP, vesting, outorga).

Tratamento fiscal varia por empresa. Erro típico do ciclo de referência: várias rodadas tentando "adivinhar" tratamento.

Tipicamente (mas confirmar SEMPRE com jurídico da empresa):
- RSU = renda do trabalho no momento do vesting, custo = valor de mercado no vesting × quantidade
- Matching = transação mercantil, custo zero, dilui custo histórico

**Regra**: para qualquer stock grant/RSU/Matching, pedir orientação POR ESCRITO ao departamento jurídico/RH antes do preenchimento. Registrar em documento perene de decisões.

### P9 — Lei 14.754 (Offshore): clareza desde o início sobre 4 componentes 🟡 OPCIONAL

> **Aplica apenas se** houver controlada offshore ou ativos no exterior sujeitos à Lei 14.754/2023.

A Lei 14.754 tem 4 componentes que se confundem:
1. **Saldo do bem (controlada)**: custo histórico em BRL + aportes
2. **Crédito de dividendos a receber (bem separado)**: lucro do ano apurado em BRL
3. **Aporte de capital no ano**: NÃO é renda — é só transferência do caixa para o bem
4. **Imposto Lei 14.754**: 15% × lucro, vai junto com saldo IRPF (não DARF separado)

Atenção crítica: campo "Aplicação Financeira" do PGD do bem da controlada offshore **não deve receber o aporte** (inflaria o rendimento Cód 12 indevidamente). Aportes apenas elevam o saldo do bem na linha "Situação em 31/12".

**Decisão irrevogável**: regime opaco vs transparência fiscal. Documentar uma vez e nunca mudar.

### P10 — PGBL é parte do patrimônio real, MESMO sem ir em Bens 🟢 UNIVERSAL

PGBL/VGBL não vai na ficha Bens (regra IRPF). MAS:
- O saldo acumulado faz parte do patrimônio real
- A valorização anual NÃO entra em Rendimentos (só no resgate)
- No cheque de consistência, a valorização do PGBL precisa ser considerada como "entrada implícita" no patrimônio total
- **Aporte PGBL no ano**: vai em Pagamentos Dedutíveis (Ficha 11 Cód 36), limitado a 12% da renda tributável

### P11 — Outras coisas que NÃO declaramos em Bens (mas que existem) 🟢 UNIVERSAL

- FGTS comum
- FMP-FGTS lastreado em FGTS (Vale, Petrobras antigas) — atenção: pode aparecer indevidamente na pré-preenchida
- PGBL/VGBL (saldo)
- Sub-ativos de Fundos Exclusivos (🟡 só se tiver fundo exclusivo) — declaramos o fundo agregado, não os sub-ativos

Mapear esses para evitar confusão no cheque de consistência.

### P13 — Hierarquia de fontes para Pagamentos Dedutíveis (Ficha 11) 🟢 UNIVERSAL

Erro típico: começar pela NFS-e municipal (subconjunto da realidade) ou pela pré-preenchida (com lacunas) e tentar usar como base. Resultado: faltam prestadores que cobraram via plano de saúde mas não emitiram NFS-e, e o cálculo de "Parc. Não Dedutível" sai errado (típico: aplicar % médio sobre o total, em vez de buscar reembolso específico por prestador).

A hierarquia correta para Ficha 11 — Pagamentos Dedutíveis:

#### Para Saúde (Cód 10/21/26)

1. **PRIMÁRIA — Extrato anual do plano de saúde**
   - Captura TODOS os prestadores que passaram pelo plano (= todo prestador médico do titular)
   - Inclui o valor de reembolso específico por prestador (necessário para "Parc. Não Dedutível")
   - **Excluir despesas de pessoas que NÃO são dependentes/alimentandos** (ex.: ex-cônjuge, parentes não-dependentes)

2. **SECUNDÁRIA — NFS-e municipal (CSV/XML do portal da prefeitura)**
   - Útil APENAS para descobrir prestadores que cobraram particular SEM passar pelo plano (raro)
   - Para validar valores brutos cobrados
   - NÃO usar como base — é subconjunto da realidade

3. **TERCIÁRIA — Pré-preenchida (DIRF Receita Saúde)**
   - Validação cruzada de prestadores
   - Se aparece prestador na pré que não está no plano nem na NFS-e → investigar
   - Receita Saúde tem total agregado — pode ser usado como sanity check

#### Para Educação (Cód 01)

1. **PRIMÁRIA — Comprovante anual emitido pela escola**
   - Escolas emitem listagem oficial das mensalidades pagas no ano
   - Solicitar à secretaria se não receber automaticamente
   - Inclui todos os pagamentos do ano com discriminação mensal

2. **SECUNDÁRIA — Comprovantes de pagamento bancário**
   - Extrato do banco que mostra os débitos efetivos
   - Útil para cross-check com a listagem da escola

3. **TERCIÁRIA — NFS-e municipal + pré-preenchida**
   - Algumas escolas emitem NFS-e (alimentando o pré-preenchimento)
   - Pré-preenchida pode trazer educação se DIRF da escola foi enviada

#### Para PGBL (Cód 36)

1. **ÚNICA fonte**: Informe oficial da entidade de previdência (Itaú Vida e Previdência, Bradesco, Brasilprev, etc.)

### P14 — Pré-preenchida: 3 papéis claros, NUNCA source of truth 🟢 UNIVERSAL

A pré-preenchida da Receita Federal tem 3 papéis VÁLIDOS — e um papel INVÁLIDO:

| Papel | Status | Como usar |
|-------|--------|-----------|
| **Source of truth** | ❌ **NUNCA** | Pré tem erros sistemáticos: classificação fiscal errada (ex.: CRI como Cód 06 quando é Cód 12); valores de fundos defasados; pagamentos de saúde incompletos; FMP-FGTS pode aparecer indevidamente; etc. |
| **Ponto de partida operacional** | ✅ OK | Importar do gov.br no PGD economiza ~80% do trabalho mecânico de input (identificação, endereço, dependentes, alguns bens, alguns rendimentos). Importar e DEPOIS corrigir item-a-item conforme hierarquia P2 |
| **Detector de fontes pagadoras faltantes** | ✅ OK | Se aparece fonte na pré que NÃO tenho informe → IR BUSCAR informe oficial. É um sinalizador de "você esqueceu de coletar X" |
| **Validação cruzada** | ✅ OK | Para cada item: comparar valor pré vs valor informe. Divergência ≥ 1% → investigar até resolver |

**REGRA CENTRAL**: pré-preenchida é APENAS validação de EXISTÊNCIA de ativos/fontes — NUNCA base primária de valor ou classificação.

#### Padrões conhecidos de erro da pré-preenchida

| Tipo de erro | Exemplo típico |
|--------------|----------------|
| Classificação fiscal errada | CRI vindo como Cód 06 quando é Cód 12 isento |
| Valor desatualizado | Cota de fundo defasada (informe oficial atualizou depois) |
| Pagamentos incompletos | Receita Saúde DIRF traz só parte dos médicos (não traz prestadores via plano) |
| Bens fantasmas (0→0) | Bens já baixados em anos passados continuam na pré |
| Bens com valor zerado em 31/12/N quando deveria ter saldo | RDB/CDB vindo R$ 0 quando informe do banco diz saldo cheio |
| Duplicação | Mesmo fundo aparece 2 vezes com nomes ligeiramente diferentes |
| Omissão de bens | CRI, FMP-FGTS, e outros simplesmente ausentes |

#### Procedimento operacional usando pré como ponto de partida

1. **Importar pré-preenchida** no PGD (1ª coisa a fazer no preenchimento)
2. **Gerar PDF inicial** logo após importar (snapshot do "estado pré")
3. **Para cada Ficha**: comparar conteúdo importado vs informes oficiais
4. **Marcar discrepâncias** na tabela de reconciliação (Fase 3)
5. **Para cada bem/rendimento na pré que NÃO tenho informe**: IR BUSCAR o informe (pode ter esquecido de coletar)
6. **Corrigir cada divergência** seguindo P2 (hierarquia de fontes)

### P16 — Batches pequenos + self-review antes de output 🟢 UNIVERSAL

#### O problema típico

Análises grandes (10+ bens de uma vez) introduzem erros que só aparecem em auditoria item-a-item:
- Parc. Não Dedutível calculada por % médio em vários prestadores
- Múltiplos erros materiais misturados em análise extensa de Bens
- Cheque de consistência com double counting

A causa raiz é tentar "engolir" muito de uma vez: contexto satura, perde-se precisão nas últimas linhas, e não há self-review antes de output.

#### Regras

1. **Tamanho de batch**: 2 a 4 itens por vez (não 10+). Exceções: tabelas de referência estática (lógicas de dedução, hierarquia de fontes) podem ser longas pois são consulta, não análise.

2. **Self-review obrigatório antes de output**:
   - Fazer o trabalho em rascunho mental
   - Revisar item por item: "esse cálculo bate?", "esse CNPJ tá certo?", "essa classificação tem suporte no informe?"
   - Marcar incertezas explicitamente ("não tenho certeza de X — preciso confirmar")
   - SÓ ENTÃO apresentar ao usuário

3. **Sinalizar progresso explicitamente**: "estou no batch 3/8 da Ficha 14. Acabei 27 bens, faltam 44."

4. **Se um batch deu erro, parar e investigar antes do próximo**: não acumular erros conceituais.

5. **Sequenciamento natural por agrupamento lógico**, não por volume:
   - Bens financeiros do mesmo custodiante (ex.: "todos os ativos no BTG" — batch coerente)
   - Bens da mesma natureza (ex.: "todos os FIPs do mesmo administrador")
   - Movimentações de um mesmo evento (ex.: "incorporação societária X → Y")

#### Onde aplicar (em ordem decrescente de relevância)

- **Fase 3 Reconciliação**: por custodiante ou por natureza
- **Fase 4 Cheque de consistência**: por componente (renda, saídas, ajustes)
- **Fase 6 Tabela mestra**: por Grupo (01 imóveis, 02 veículos, 03 participações, ...)
- **Fase 7 Preenchimento**: por Ficha ou por batch dentro da Ficha 14

### P17 — STATUS sempre atualizado (sobrevive a perda de contexto) 🟢 UNIVERSAL

#### O problema típico

Em ciclos longos com várias sessões, o contexto pode ser compactado ou perdido. Recuperar onde se parou leva tempo se o estado do trabalho está espalhado em vários arquivos sem um "ponto único".

Em sessões futuras, novo Claude começa sem saber onde paramos.

#### Solução: `irpf/<ano>/STATUS.md` perpetuamente atualizado

Um arquivo MD único que representa "onde estamos agora" no ciclo. Atualizado a CADA checkpoint significativo.

#### Estrutura padrão de `STATUS.md`

```markdown
---
data_ultima_atualizacao: <ISO date>
fase_atual: <0|0.5|1|2|3|4|5|6|6.5|7|8|9>
status_geral: <em_curso|bloqueado|completed>
---

# Status — IRPF <ano-exercicio>

## Onde paramos
[descrição curta — 2-3 linhas — do que foi feito na última sessão e onde paramos]

## Próximo passo
[ação específica e imediata para o próximo turno de trabalho]

## Bloqueios ativos
- [item bloqueante 1 + o que precisa para destravar]
- [...]

## Decisões tomadas neste ciclo (não em decisoes.md ainda)
- [decisão 1]
- [decisão 2]

## Achados ainda não documentados
- [achado 1 que ainda não virou nota em wiki/ ou em 02*]

## Dados de input recebidos (preencher apenas os que se aplicam ao perfil)
- [I1 PTAX: confirmado/pendente — valor] (🟡 só se houver exterior)
- [I2 Family Office/consolidador: confirmado/pendente — link] (🟡 só se houver consolidador)
- [I3 Memórias fundos: confirmado/pendente] (🟡 só se houver fundos com distribuição)
- [I4 Stock grant jurídico: confirmado/pendente] (🟡 só se houver stock grants)
- [I5 Decisões irrevogáveis: revisado/pendente] (🟢 universal)
- [I6 Senhas PDFs: confirmado/pendente] (🟢 universal)

## Cheque de consistência atual
- ΔPatrimônio medido: R$ X
- ΔPatrimônio esperado: R$ Y
- Gap: R$ Z (W%)
- Status: <verde < 0.1% | amarelo 0.1-1% | vermelho > 1%>

## Pendências por Fase
- Fase 0 (manuais): [completed | em_curso | pendente]
- Fase 0.5 (estudo manuais): [...]
- Fase 1 (coleta): [...]
- Fase 2 (parse): [...]
- Fase 3 (reconciliação): [...]
- Fase 4 (foto+consistência): [...]
- Fase 5 (simulação): [...]
- Fase 6 (tabela mestra): [...]
- Fase 6.5 (PGD KB): [...]
- Fase 7 (preenchimento): [...]
- Fase 8 (pente fino): [...]
- Fase 9 (entrega): [...]

## Lista de tasks ativas (mirror de TaskList do agente)
[copiar lista de tasks do TaskList do Claude Code, manter sincronizado]

## Notas para próxima sessão
[qualquer coisa que ajude novo Claude a continuar — links, contexto importante, etc.]
```

#### Quando atualizar STATUS.md

1. **Ao fim de cada Fase** — obrigatório
2. **Ao tomar decisão material** — obrigatório
3. **Ao identificar achado material** (algo que vai para `wiki/` depois) — obrigatório
4. **Antes de pausar sessão** — obrigatório
5. **Ao receber input externo** (PTAX, relatório do consolidador, etc.) — obrigatório

#### Padrão de boa prática

- Atualizar STATUS.md ANTES de mandar a resposta final ao usuário em checkpoints significativos
- Tratar STATUS.md como "save game" do ciclo
- Em sessão nova: **PRIMEIRA AÇÃO** deve ser ler STATUS.md para entender estado

### P15 — Pré como "alarme de coleta incompleta" 🟢 UNIVERSAL

Use cada item da pré-preenchida como alarme: "se está aqui, eu deveria ter o informe oficial". Lista de checks na Fase 1 (Coleta):

- [ ] Para cada fonte pagadora PJ na pré → tenho informe daquela empresa?
- [ ] Para cada banco com CC na pré → tenho informe daquele banco?
- [ ] Para cada corretora com ativos na pré → tenho informe daquela corretora?
- [ ] Para cada plano de previdência → tenho informe PGBL/VGBL?
- [ ] Para cada beneficiário de Pagamentos → tenho documentação do pagamento?

Se algum item na pré não tem informe coletado → tarefa de coleta pendente.

### P12 — Documentar TODOS os DARFs pagos no ano-base, com data e valor 🟢 UNIVERSAL

Erro típico: "inventar" 2 DARFs (saldo IRPF + Lei 14.754 separado) quando havia apenas 1 DARF único — o PGD soma tudo em um saldo. Não inventar dois DARFs onde só houve um.

Documentar:
- Saldo IRPF do ano anterior, quotas, datas de pagamento (universal — quase todos pagam algo)
- DARFs específicos: RV swing-trade, day-trade, carnê-leão (🟡 só se aplicar)
- DARF Lei 14.754 (🟡 só se aplicar)

---

## 0b. Dados externos pré-disponibilizados (INPUTS)

Antes de cada ciclo IRPF, alguns dados são FATOS DO MUNDO REAL que vêm de fontes externas (BCB, consolidador/family office, memórias de fundos). Claude não os deduz — os RECEBE. Esses dados entram no plano como **inputs explícitos**.

A distinção é importante porque:
- **Input válido**: o que Claude não conseguiria inferir mesmo lendo todos os documentos (gastos consolidados pelo family office, PTAX BCB, memórias de fundos detalhadas)
- **Não-input (trabalho de Claude)**: regras IRPF, classificações fiscais, hierarquia de fontes, identificação de bens — descobertos por análise

> **Para perfil Tipo S**: a maioria desses inputs (I1, I2, I3, I4) não se aplica. O usuário precisa apenas confirmar I5 (decisões perenes — endereço, dependentes, restituição) e I6 (senhas dos seus PDFs).

### Lista padrão de inputs externos por ciclo

#### I1 — PTAX 31/12 do ano-base (BCB Sisbacen) 🟡 OPCIONAL

> Aplica apenas se houver ativos em moeda estrangeira ou controlada offshore.

Consultar no [BCB Olinda Sisbacen](https://www4.bcb.gov.br/Download/fechamento/) ou pela API Olinda. Formato esperado:

```
PTAX 31/12/<ANO>:
  Compra USD/BRL: X,XXXX
  Venda USD/BRL: X,XXXX (usado para Lei 14.754)
```

#### I2 — Relatório do Family Office / Consolidador (anual) 🟡 OPCIONAL

> Aplica apenas se o usuário tem consolidador (family office, contador que consolida tudo).

O usuário solicita ao consolidador e fornece:

```
Gastos anuais consolidados <ANO>:
  Gastos Brasil: R$ X.XXX.XXX (inclui condomínio, IPTU, saúde, educação, alimentação, lazer)
  Gastos exterior: R$ XXX.XXX
  Taxa administração consolidador: R$ XXX.XXX
  TOTAL: R$ X.XXX.XXX

Patrimônio consolidado 31/12/<ANO>:
  Carteira Local (BRL): R$ XX.XXX.XXX
  Carteira Internacional (USD): X.XXX.XXX
  Listagem completa de ativos (custódia + custo + mercado + classificação fiscal)

Impostos pagos em <ANO>:
  IRRF retido (agregado): R$ X.XXX.XXX
  DARF saldo IRPF anterior: R$ X.XXX.XXX
  Outros DARFs: detalhar
```

#### I3 — Memórias de cálculo de fundos com distribuições no ano 🟡 OPCIONAL

> Aplica apenas se houver fundos (FIP, PE, multimercado) com distribuição/resgate no ano.

Para CADA fundo de PE/FIP/Multimercado que distribuiu/resgatou no ano:
- Relatório do administrador (não do custodiante — eles podem inflar valores)
- Componentes: valor distribuído, taxa performance, IRPF retido, valor líquido, custo de aquisição

#### I4 — Stock grants / RSU / Matching — orientação jurídica POR ESCRITO 🟡 OPCIONAL

> Aplica apenas se houve stock grants no ano (RSU, Matching, ESOP, etc.).

O usuário fornece orientação por escrito do departamento jurídico da empresa:
- Tratamento fiscal de cada componente (RSU, Matching, ESOP, etc.)
- Custo a declarar
- Como tratar diluição

#### I5 — Decisões irrevogáveis e dados perenes do contribuinte 🟢 UNIVERSAL

Coisas que não mudam ano a ano (atualizar apenas se houver mudança):
- Endereço, CPF, ocupação
- Dependentes/alimentandos (CPFs, datas, processo CNJ se for alimentando)
- Lei 14.754 (🟡 só se aplicar): regime opaco vs transparência fiscal — IRREVOGÁVEL após primeira opção
- Restituição: PIX (chave preferida) vs conta bancária
- Conta de pagamento/débito automático
- Imóveis principais com custo histórico fixo
- Participações societárias com custo histórico
- Acordo judicial alimentandos: processo CNJ + Vara + Comarca + Data (🟡 só se aplicar)

#### I6 — Senhas conhecidas de PDFs específicos 🟢 UNIVERSAL

A cada ciclo, o usuário confirma as senhas dos PDFs protegidos. Estratégia de senha em ordem: vazio → CPF cheio → primeiros 4-6 dígitos do CPF → 8 dígitos centrais → qpdf --decrypt.

### O que NÃO entra como input (trabalho de análise)

| Tópico | Por quê é responsabilidade de análise |
|--------|---------------------------------------|
| Regras IRPF (FMP-FGTS não declara, PGBL fora de Bens, etc.) | Ler manual oficial RFB |
| Classificação fiscal de cada bem (Cód 06 vs 12 vs 99) | Cruzar com informe + Perguntão |
| Hierarquia de fontes (P2) | Princípio metodológico do plano |
| Fórmula do cheque de consistência | Princípio metodológico do plano |
| Identificação de bens duplicados, nomes errados, sub-ativos de fundos exclusivos | Reconciliação item-a-item |
| Saúde/educação dentro vs fora do consumo total | Cruzar Ficha 11 com gastos totais |

---

## 1. Estrutura de fases — Plano refinado

### FASE 0 — Preparação macro (Semana 1)

**Duração estimada**: 1 dia

**Output**: `01-notas-manual.md` + `00-checklist-coleta.md` atualizados

#### Atividades
1. Ler manual oficial IRPF do exercício
2. Atualizar índices: PTAX 31/12 venda (BCB Sisbacen), IPCA acumulado, IGP-M
3. Atualizar tabelas: dependentes, cap educação, progressiva
4. Atualizar regras: novas leis (ex.: para IRPF do próximo exercício — Lei 15.270/2025 (vigência a partir do exercício corrente) IRPFM 10%, LC 224/2025 (vigência a partir do exercício corrente) JCP 17,5%)
5. Calendário: prazo entrega, vencimentos
6. Identificar fontes de coleta:
   - Consolidador/family office (🟡 só se houver): solicitar relatório anual + comparativo + movimentações
   - Custodiantes: lista completa de portais a acessar
7. Decisão de modelo: completa vs simplificada (modelo completa geralmente vence quando deduções > teto simplificado)
8. Decisão Lei 14.754 (🟡 só se houver controlada offshore): transparência fiscal ou opaco — IRREVOGÁVEL após primeira opção

### FASE 0.5 — Estudo dos manuais oficiais (Semana 1) — NOVA

**Duração estimada**: 1 dia

**Output**: `wiki/manual-irpf-<ano>.md` — regras destiladas relevantes para o perfil do contribuinte

#### Por que essa fase existe

Na rodada IRPF do exercício corrente cometi vários erros que teriam sido evitados se eu tivesse lido o manual oficial RFB no início:

- Erro #16 (FMP-FGTS marcado para declarar — viola regra FGTS)
- Erro #14 (inventei 2 DARFs em vez de 1 único)
- Erro #15 (saúde/educação como linha extra no cheque)
- Erro #2 (confiei no informe BTG sem entender que rendimento líquido = valor recebido - custo)

Esses erros existem porque "fui aprendendo regras conforme errava". Com manual estudado primeiro, não acontecem.

#### Documentos a baixar a CADA ciclo

| Documento | Onde baixar | Tamanho típico |
|-----------|-------------|----------------|
| **Manual de Preenchimento IRPF** (exercício do ano) | gov.br/receitafederal/programa-irpf | ~150 páginas |
| **Perguntão IRPF** (perguntas frequentes oficial) | gov.br/receitafederal/perguntao | ~250 páginas |
| **Instrução Normativa do ano** (publicada em fev/mar) | sítio RFB Atos Normativos | ~30 páginas |
| **IN específica Lei 14.754** (se houver atualização) | sítio RFB | varia |
| **Tabela Progressiva do exercício** | site RFB | 1 página |

Salvar todos em `documents/<ano>/manuais-rfb/`.

#### Documentos complementares (opcionais)

- Manual operacional do banco/corretora principal (útil mas não substitui o RFB)
- Guia de organização fiscal anual produzido pelo próprio contribuinte ou family office (se houver)

#### Procedimento de estudo + extração para wiki

1. **Ler o manual oficial RFB completo** (skim primeiro, depois aprofundar nas seções relevantes ao perfil do titular)
2. **Ler o Perguntão** focado em perguntas relevantes:
   - Bens e Direitos: imóveis, veículos, participações societárias, fundos exclusivos
   - Rendimentos isentos: dividendos, CRI/CRA/LCI/LCA, FIP-IE
   - Rendimentos exclusivos: JCP, fundos come-cotas, ganhos resgate
   - Renda variável: ações, fundos imobiliários, day-trade
   - Lei 14.754: offshore controlada, transparência fiscal
   - Pensão alimentícia: alimentandos vs dependentes
   - Saúde/educação: dedutibilidade, caps
   - PGBL/VGBL: dedução de aporte, tributação no resgate
   - FGTS/FMP-FGTS: não declara
3. **Destilar para `wiki/manual-irpf-<ano>.md`** o que afeta especificamente o perfil do titular

#### Estrutura sugerida de `wiki/manual-irpf-<ano>.md`

```markdown
---
data: <data>
exercicio: <ano-exercicio>
ano_base: <ano-base>
fontes:
  - Manual de Preenchimento IRPF <ano-exercicio>
  - Perguntão IRPF <ano-exercicio>
  - IN RFB <numero>
status: revisado
---

# Manual IRPF <ano-exercicio> — Regras destiladas para perfil do contribuinte

## 1. Mudanças vs ciclo anterior
[itens que mudaram entre ciclo passado e atual]

## 2. Tabelas e índices do exercício
[progressiva, dependente, cap educação, PGBL limit, etc.]

## 3. Regras críticas para bens
[FGTS/FMP-FGTS, PGBL, fundos exclusivos sub-ativos, custo histórico vs mercado, ...]

## 4. Regras críticas para rendimentos
[isentos por código, exclusivos por código, Lei 14.754, ...]

## 5. Regras críticas para pagamentos dedutíveis
[netting saúde com plano, cap educação por pessoa, dedutibilidade alimentandos, ...]

## 6. Regras críticas Lei 14.754
[apuração, transparência fiscal, distribuição, variação cambial, ...]

## 7. Regras críticas Renda Variável
[swing-trade vs day-trade, compensação prejuízos, isenção R$ 20k mês ações, ...]

## 8. Calendário e prazos
[entrega, vencimento, parcelamento, retificadora, ...]

## 9. Multas e penalidades
[atraso, omissão, malha fina, ...]

## 10. Novidades legislativas do exercício
[novas leis, INs, mudanças de procedimento, ...]
```

#### Critério de "fase 0.5 concluída"

- `wiki/manual-irpf-<ano>.md` produzido com ≥ 10 seções
- Cobertura de TODOS os tópicos relevantes ao perfil do contribuinte (offshore se aplicável, stock grants se aplicável, alimentandos se aplicável, fundos exclusivos se aplicável, etc.)
- Lista de mudanças vs ciclo anterior identificada (se há nova IN, nova lei)
- Padrões que afetam o perfil claramente documentados

### FASE 1 — Coleta exaustiva (Semana 1-2)

**Duração estimada**: 3-5 dias

**Output**: `documents/<ano>/` populado completamente

#### Etapa 1.1 — Consolidador / Family Office 🟡 OPCIONAL (CRÍTICO se houver)

> Aplica apenas se o contribuinte tem consolidador. Para perfis Tipo S/M sem consolidador, pular para Etapa 1.2.

Solicitar ao consolidador (em um único email com tudo):

```
Solicitação ao Consolidador — IRPF Ano-Calendário <ANO>

1. Relatório anual de patrimônio em 31/12/<ANO>:
   - Por ativo: valor de mercado E custo histórico (essencial para IRPF)
   - CNPJ, custódia, classificação fiscal (isento/exclusivo/RV)
   - Identificação clara: Lei 14.754, FIP isento, fundo exclusivo, etc.

2. Comparativo patrimonial 31/12/<ANO-1> vs 31/12/<ANO>:
   - Por ativo, com movimentações líquidas
   - Valorização vs aplicação/resgate

3. Movimentações detalhadas <ANO>:
   - Aplicações novas
   - Resgates (com data e valor recebido líquido)
   - Distribuições/dividendos recebidos (data e valor)
   - Taxas e custos operacionais

4. Saídas de caixa <ANO> (gastos):
   - Brasil (com categorias: condomínio, IPTU, saúde, educação, etc.)
   - Exterior (broker estrangeiro, outros)
   - Taxa do consolidador
   - Outras saídas (transferências, aportes em empresas, etc.)

5. Impostos pagos em <ANO>:
   - IRRF retido na fonte (total)
   - DARFs (com data, valor, código)
   - IRPF retido em fundos exclusivos (detalhado por fundo se possível)

6. Movimentações offshore <ANO> (🟡 se aplicável):
   - Lucro contábil BRGAAP apurado em 31/12/<ANO>
   - Aportes do contribuinte
   - Distribuições recebidas pelo contribuinte (USD e BRL)
   - Imposto pago no exterior (se houver)
```

#### Etapa 1.2 — Custodiantes (lista por categoria)

Para cada fonte, identificar e baixar. A lista abaixo é genérica — o contribuinte preenche conforme seu próprio conjunto de custodiantes:

| Categoria | Quando se aplica | Custodiantes típicos (exemplos genéricos) |
|-----------|------------------|-------------------------------------------|
| **PJ fontes pagadoras** | 🟢 universal | Empregador CLT, empresas de PJ, conselho de administração, cashback de corretora |
| **Bancos PF** | 🟢 universal | Banco principal (CC + Poupança + RDB/CDB + LCI/LCA), bancos digitais (Nubank, Inter, C6, PicPay) |
| **Corretoras locais** | 🟡 se houver RV/fundos | BTG, Itaú Corretora, XP, etc. |
| **Administradores fundos** | 🟡 se houver fundos | Administradores específicos dos fundos (TMF, Singulare, Sharp, etc.) |
| **Empresas controladas** | 🟡 se houver | Empresas onde o contribuinte é sócio (Reinf + AD) |
| **Escriturador de ações** | 🟡 se houver ações nominativas | Itaú escriturador (várias empresas listadas) |
| **Previdência** | 🟡 se houver PGBL/VGBL | Itaú Vida e Previdência, Bradesco, Brasilprev, etc. |
| **Offshore** | 🟡 se houver exterior | Broker estrangeiro, administrador da controlada |
| **Saúde + Educação** | 🟢 universal | Plano de saúde, Receita Saúde (DIRF), NFS-e do município |

#### Etapa 1.3 — Pré-preenchida

Baixar do gov.br assim que disponível. **Tratar como sugestão, não fonte da verdade.**

### FASE 2 — Parse EXAUSTIVO (Semana 2)

**Duração estimada**: 4-6 dias

**Output**: `02a` a `02h` produzidos a partir do parse de TODOS os documentos

#### Regras do parse exaustivo

1. **TODO PDF/CSV/XML em `documents/<ano>/` é lido** — sem exceção, mesmo que pareça redundante
2. **Cada parse gera nota explícita** sobre o que continha
3. **Cruzar com consolidador/family office** após cada parse, se houver (fonte primária)
4. **Senha de PDF**: estratégia em ordem — vazio → CPF cheio → 4 primeiros CPF → 5 primeiros CPF → 6 primeiros CPF → 8 centrais → qpdf

#### Sub-etapas

- **1.1** — Parse declaração ano-anterior (`02f-declaracao-anterior.md`)
- **1.2** — Parse acordos judiciais, dados operacionais offshore (`02g`)
- **1.3** — Parse de TODOS os informes (`02a-02e`)
- **1.4** — Pagamentos dedutíveis seguindo hierarquia P13 (`02h`)

#### Sub-step 1.4 detalhada — Pagamentos Dedutíveis (REFINADA)

Aplicar P13 rigorosamente:

##### Saúde

**Step 1**: Parsear extrato ANUAL COMPLETO do plano de saúde
```
Para cada linha do extrato do plano:
  - Prestador (nome + CNPJ)
  - Paciente (titular / dependente / alimentando — EXCLUIR pessoas que não são dependentes/alimentandos, ex.: ex-cônjuge)
  - Contrato (se houver mais de um — ex.: plano individual + plano empresa)
  - Valor cobrado
  - Valor reembolsado (= Parc. Não Dedutível)
  - Valor dedutível = Valor cobrado − Valor reembolsado
```

**Step 2**: Para cada prestador NO extrato do plano mas SEM NFS-e municipal (= prestador fora do município ou que não emite no portal):
```
  - Confirmar com o usuário se houve pagamento real (e quanto)
  - Se confirmou: declarar valor exato
  - Se valor pequeno (< R$ 500) e sem comprovante: pode ficar fora (decisão conservadora)
```

**Step 3**: Para cada prestador NA NFS-e municipal mas SEM extrato do plano (cobrou particular sem usar plano):
```
  - Valor cobrado = valor da NFS-e
  - Parc. Não Dedutível = 0 (plano não reembolsou)
  - Declarar valor integral como dedutível
```

**Step 4**: Para cada prestador NA pré-preenchida mas SEM nem extrato do plano nem NFS-e:
```
  - INVESTIGAR — pode ser prestador legítimo esquecido
  - Usuário confirma se houve pagamento real
  - Se sim, adicionar; se não, ignorar
```

**Step 5**: Produzir tabela final com colunas:
- Linha # | Cód | Prestador | CNPJ | Paciente | Valor Pago | Parc. Não Dedutível | Fonte
- Total Valor Pago / Total Parc. Não Dedutível / Dedução Efetiva

##### Educação

**Step 1**: Solicitar a cada escola o comprovante anual de mensalidades pagas
```
Para cada filho/dependente/alimentando:
  - Listar todos os pagamentos do ano (mês a mês ideal)
  - Identificar: titular do recibo, valor, data
```

**Step 2**: Aplicar cap de educação por pessoa/ano (consultar Manual RFB para o valor do exercício)
```
Para cada pessoa:
  - Total pago no ano (bruto)
  - Cap dedutível = mínimo(total pago, cap por pessoa)
  - Parc. Não Dedutível = total pago − cap dedutível

Exemplo numérico (cap hipotético R$ 3.561,50):
  - Total pago em uma escola: R$ 112.122,00
  - Cap educação: R$ 3.561,50
  - Parc. Não Dedutível = R$ 112.122,00 − R$ 3.561,50 = R$ 108.560,50
```

**Step 3**: Lançar uma linha por escola por aluno na Ficha 11 Cód 01

##### PGBL

**Step 1**: Obter informe oficial da entidade de previdência
**Step 2**: Lançar uma única linha na Ficha 11 Cód 36 com valor total pago no ano
**Step 3**: Validar que não excede 12% da renda tributável do titular (regra IRPF)

##### Pensão alimentícia

**Step 1**: Confirmar com o usuário se houve pagamento de pensão no ano
**Step 2**: Se sim: documentar valores mensais + comprovantes
**Step 3**: Lançar na Ficha "Pagamentos a Alimentandos" (NÃO na Ficha 11 Cód 30 — códigos da Ficha 11 não cobrem pensão judicial; é ficha separada)

#### Lógicas de dedução — referência rápida

Para reduzir tempo de pesquisa, documentar AGORA as principais regras de dedução:

| Tipo de despesa | Dedutível? | Cap? | Quem pode declarar? | Código Ficha 11 |
|-----------------|-----------|------|--------------------|-----------------| 
| Médico PF (médico autônomo) | Sim | Sem cap | Titular pode declarar próprias + de dependentes + de alimentandos (se acordo judicial cobrir) | 10 |
| Médico PJ (clínica) | Sim | Sem cap | Idem | 21 |
| Plano de saúde | Sim — valor pago menos reembolso | Sem cap | Titular para si + dependentes + alimentandos | 26 |
| Dentista | Sim | Sem cap | Idem | 11 (PF) / 21 (PJ) |
| Psicólogo / Fisioterapeuta | Sim | Sem cap | Idem | 10 ou 21 |
| Fonoaudiólogo / Nutricionista (para casos médicos) | Sim | Sem cap | Idem | 10 ou 21 |
| Educação infantil/fundamental/médio/superior | Sim | Cap por pessoa/ano (consultar Manual RFB do exercício) | Titular para si + dependentes + alimentandos | 01 |
| Material escolar, uniforme, transporte | **NÃO dedutível** | — | — | — |
| Cursos livres, idiomas, esportes, lazer | **NÃO dedutível** | — | — | — |
| Academia, fitness, vitaminas | **NÃO dedutível** | — | — | — |
| PGBL (previdência complementar) | Sim | 12% da renda tributável | Titular | 36 |
| VGBL | **NÃO dedutível** | — | — | — |
| Pensão alimentícia (acordo judicial) | Sim | Sem cap | Titular | Ficha Alimentandos (separada) |
| Pensão alimentícia (acordo extrajudicial sem escritura pública) | **NÃO dedutível** | — | — | — |
| Doações (com lei específica — Fundo Idoso, ECA) | Sim | Cap específico por programa | Titular | Ficha Doações |
| Honorários advocatícios | **NÃO dedutível** (regra geral) | — | — | — |
| Despesas judiciais (custas, taxas) | **NÃO dedutível** | — | — | — |

⚠ **Regra crítica para alimentandos**: despesas de saúde e educação de alimentandos só são dedutíveis pelo titular SE o acordo judicial expressamente atribui responsabilidade ao titular. Validar SEMPRE com o acordo judicial antes de declarar.

⚠ **Regra crítica para netting com plano de saúde**: o valor a declarar é (Valor Pago) − (Valor Reembolsado pelo plano). Se o plano reembolsou 100%, dedução = 0. Se reembolsou 50%, dedução = 50% do valor pago. Buscar o reembolso ESPECÍFICO por prestador no extrato do plano — NUNCA aplicar % médio sobre o total.

### FASE 3 — Reconciliação ITEM A ITEM (Semana 2-3)

**Duração estimada**: 2-3 dias

**Output**: `03-reconciliacao-completa.md` (tabela linha-a-linha)

#### Estrutura da tabela mestra

| Bem | Pré | Informe Custodiante | Memória Fundo | Consolidador (se houver) | Decisão |
|-----|----:|--------------------:|--------------:|-------:|---------|

Para CADA bem da pré + CADA ativo do consolidador (se houver):
- Cruzar nome (atenção a typos sutis: nomes muito parecidos com 1-2 letras diferentes)
- Cruzar CNPJ (atenção a fundos com mais de uma conta)
- Cruzar classificação fiscal (isento/exclusivo/RV)
- Cruzar valor (mercado vs custo)
- **Se há divergência**: investigar até resolver

#### Tipos de divergência a tratar com cuidado

1. **Pré classifica errado**: CRI vindo como Cód 06 quando é Cód 12 (vence informe)
2. **Informe do custodiante inflado**: FIP com R$ 5M no informe quando rendimento real era R$ 2,3M (vence memória do fundo) — 🟡 se houver fundos
3. **Nome diferente**: mesmo bem com nome ligeiramente diferente em pré vs informe (vence informe oficial)
4. **Fundos com nomes parecidos**: dois fundos com nomes semelhantes mas CNPJs diferentes — cuidado para não confundir
5. **Sub-ativos de fundos exclusivos**: o fundo exclusivo contém sub-ativos internos, mas declaramos só o fundo agregado — NÃO declarar sub-ativos individualmente (🟡 só se houver fundo exclusivo)
6. **Bens previdenciários**: PGBL/VGBL NÃO vão em Bens
7. **FGTS/FMP-FGTS**: NÃO vai em Bens

### FASE 4 — Foto inicial 3-way + Cheque de consistência IMEDIATO

**Duração estimada**: 1 dia

**Output**: `03b-foto-inicial.md` + `04-consistencia.md`

#### Cheque de consistência (regime CAIXA — fórmula final)

```
Δ Patrimônio = Entradas líquidas − Aporte PGBL − Gastos

Onde:
  Entradas líquidas = Rendimentos brutos totais − IRRF − DARFs pagos no ano
  Aporte PGBL = saída de caixa que vira PGBL (não declara em Bens)
  Gastos = consumo total no ano (consumo pessoal + IPTU + saúde + educação + lazer + etc.)
```

**Atenção**:
- Saúde/Educação JÁ ESTÃO dentro de "Gastos" — NÃO subtrair separadamente como linha extra
- DARFs em <ANO> são geralmente UM único pagamento (saldo IRPF) — Lei 14.754 (se aplicável) entra dentro desse saldo
- Lei 14.754 lucro do ano-base entra como rendimento + como bem novo (Crédito) — net zero efeito em caixa (🟡 só se aplicável)
- RSU recebida em ações: rendimento bruto entra (líquido vira ações no Bem) — net zero (🟡 só se houver stock grants)
- Valorização PGBL: parte do patrimônio real, mas não declara

**Threshold**: gap < 0,1% do patrimônio = OK; > 1% = problema material.

**Para perfil Tipo S** (CLT puro): a fórmula simplifica para `ΔPatrimônio ≈ salário líquido + restituição IR − gastos`. Não precisa de consolidador para fechar.

### FASE 5 — Simulação de imposto + Decisões finais

**Duração estimada**: 1 dia (Tipo S: 1-2 horas)

**Output**: `06-simulacao.md`

- Cálculo manual do IRPF devido (tabela progressiva) — universal
- Cálculo manual Lei 14.754 (15% × lucro offshore) — 🟡 só se aplicável
- Comparação modelo completo vs simplificado — universal
- Decisão: quota única vs parcelado — universal
- Decisão restituição: PIX (chave preferida) vs conta bancária — universal

### FASE 6 — Tabela mestra de preenchimento (ANTES de abrir PGD)

**Duração estimada**: 1 dia

**Output**: `07-tabela-mestra-preenchimento.md`

Estrutura:
| Bem # (declaração anterior) | Bem # (PGD após import) | Discriminação | Saldo 31/12/N-1 | Saldo 31/12/N | Cód | CNPJ | Fonte da verdade |
|-----|-----|---|----:|----:|----|----|-----|

**Ao abrir o PGD pela primeira vez**: capturar numeração interna (1, 2, 3, ...) e atualizar coluna "Bem # (PGD)".

### FASE 6.5 — PGD Knowledge Base (NOVA — em ciclos onde Codex será usado)

**Duração estimada**: 1-2 dias (primeira vez); ~2h em ciclos futuros (atualizar)

**Output**: `wiki/pgd-knowledge-base.md` (perene, atualizar a cada ciclo) + `documents/<ano>/pgd-screenshots/`

#### Por que essa fase existe

Na rodada IRPF do exercício corrente, ficou claro que:

1. **Eu (Claude) não tenho visão do PGD em tempo real** — só vejo o que você manda em screenshot
2. **Toda vez que você abria uma tela diferente, eu pedia screenshot** — fluxo lento e frustrante
3. **Codex Computer Use teve problemas** (duplo clique não funcionou, contexto insuficiente sobre layout do PGD)
4. **A numeração interna do PGD (1-71)** só apareceu quando você mandou screenshots — antes eu trabalhava com numeração da declaração 2024

Se tivéssemos uma base de conhecimento estruturada do PGD, eu daria orientações campo-a-campo precisas. E o Codex teria contexto para automatizar com confiança.

#### Estrutura proposta `wiki/pgd-knowledge-base.md`

```markdown
# PGD Knowledge Base — Programa Gerador IRPF

## Convenções
- Versão do PGD coberta: <versão>
- Plataforma: Mac/Windows/Linux

## Janelas e fichas (mapa de navegação)
- Menu principal lateral esquerdo: lista de fichas
- Ordem padrão das fichas
- Hierarquia: ficha → sub-ficha (ex.: Bens e Direitos → Editar Bem → Demonstrativo Lei 14.754)

## Por ficha

### Ficha 1 — Identificação
- Tela principal: layout
- Campos: nome, CPF, data nasc, raça/cor, endereço, ocupação, etc.
- Como configurar PIX restituição
- Como preencher recibo declaração anterior

### Ficha 2 — Dependentes
- Como adicionar dependente
- Campo "mora com titular"
- Cálculo automático dedução

### Ficha 3 — Alimentandos
- Diferença Alimentando vs Dependente
- Campos críticos: "Alimentando do", processo CNJ, Vara cível
- Erros comuns (vara com ponto extra, processo sem -29)

### Ficha 6 — Rendimentos Isentos
- Sub-categorias por código (09, 12, 13, 99)
- Como adicionar fonte pagadora
- Onde declarar variação cambial isenta (Lei 14.754)

### Ficha 7 — Rendimentos Sujeitos à Tributação Exclusiva
- Sub-categorias (06, 10, 12)
- Como o PGD calcula automaticamente o Cód 12 a partir dos campos Lei 14.754 do bem da controlada offshore (🟡 só se aplicável)
- Atenção: campo "Aplicação Financeira" do Bem da controlada offshore NÃO recebe aporte (🟡 só se aplicável)

### Ficha 11 — Pagamentos Efetuados
- Como adicionar pagamento
- Códigos (01 educação, 10 médico PF, 21 médico PJ, 26 plano saúde, 36 PGBL)
- Parc. Não Dedutível — cálculo manual
- Atribuição (Titular/Dependente/Alimentando)

### Ficha 14 — Bens e Direitos
- Grupos (01 Imóveis, 02 Veículos, 03 Participações, 04 Aplicações, 05 Créditos, 06 Contas, 07 Fundos, 99 Outros)
- Códigos por Grupo
- Atalhos: botão "Novo", "Editar", "Excluir", "Repetir valores"
- Como funciona "Bem ou direito pertencente ao: Titular/Dependente"
- Numeração interna (1-N) — capturar logo após importar pré-preenchida
- Para bens no exterior (Cód 99): campos extras (Aplicação Financeira, Lucros e Dividendos, Imposto Pago Exterior/IRRF Brasil)

### Ficha Renda Variável
- Mês a mês (janeiro a dezembro)
- Mercado à Vista Ações vs Day-trade
- IR fonte Lei 11.033/2004
- Compensação de prejuízos

### Resumo / Cálculo do Imposto
- Como o PGD calcula automaticamente
- Onde aparece: base de cálculo, imposto devido, imposto Lei 14.754, imposto pago, saldo a pagar/restituir
- Modelo completo vs simplificado

## Comportamentos do PGD (importantes)

### Atalhos
- Cmd+S (Mac) / Ctrl+S (Win): salvar
- Importar de gov.br: Menu Importações
- Verificar Erros: Menu Ferramentas → Verificar Avisos e Erros
- Gravar Cópia (.DEC): Menu Ferramentas → Gravar Cópia

### Quirks conhecidos
- Bens novos criados em branco viram "zumbis" (0,00→0,00 sem discriminação) — excluir antes de submeter
- Campo "Lucros e Dividendos > Valor Recebido" em branco vs 0,00: funcionalmente igual, mas preferir 0,00 explícito
- Vara cível com ponto extra ("8A." vs "8A"): pode causar validação CNJ falhar
- Discriminação tem limite de caracteres (truncar não bom)

### Validações que o PGD aplica automaticamente
- CPF dos dependentes/alimentandos
- Processo CNJ (precisa do -XX após número base)
- Cap educação por pessoa (consultar Manual RFB do exercício)
- Limite PGBL (12% renda tributável)
- Cálculo automático do Cód 12 Lei 14.754 (🟡 só se aplicável)

## Erros comuns ao usar PGD
- Bens 0/0 zumbi (bens novos criados em branco)
- Aporte em controlada offshore lançado no campo "Aplicação Financeira" (inflando Cód 12 indevidamente — 🟡 só se aplicável)
- Saldo de fundo do ano anterior confundindo com ano-base atual
- Esquecer de preencher "Titular/Dependente" em bens novos
```

#### Como construir esta base no PRIMEIRO ciclo onde for criada

Sessão de captura de telas:
1. Abrir PGD com declaração de exemplo
2. Para cada ficha relevante: tirar screenshot da tela principal + telas de edição
3. Salvar em `documents/<ano>/pgd-screenshots/<ficha>/<numero>.png`
4. Documentar campos em `wiki/pgd-knowledge-base.md`
5. Para cada quirk descoberto: documentar com nota e screenshot

#### Custo

- Primeira vez: ~6-8 horas de captura sistemática
- Atualizar a cada ciclo: ~2h (mudanças do PGD)

#### Benefício

- Eu dou orientações campo-a-campo precisas sem precisar de screenshot a cada passo
- Codex Computer Use tem contexto suficiente para automatizar com confiança
- Documentação perene da KB para o próprio usuário consultar

### FASE 7 — Preenchimento no PGD com tabela mestra

**Duração estimada**: 1 dia (não vários — o trabalho duro está feito)

**Output**: PDF temp validado

Sequência:
1. Importar pré-preenchida do gov.br
2. **Capturar numeração PGD** (imprimir tela ou exportar para PDF temp inicial)
3. Aplicar mudanças na tabela mestra (`07`)
4. Gerar nova versão temp
5. Comparar com tabela mestra (sanity check automatizado se possível)
6. Verificar Avisos e Erros (Ferramentas → Verificar)

### FASE 8 — Pente fino + Cheque de consistência final

**Duração estimada**: 0,5 dia (Tipo S: ~1 hora)

**Output**: `08-pente-fino-final.md`

Verificações obrigatórias:
- ✅ Totais Ficha 14 batem com tabela mestra
- ✅ Total Ficha 7 (Cód 06 + 10 + 12) bate
- ✅ DARF Lei 14.754 = 15% × lucro do ano (🟡 só se aplicável)
- ✅ Cheque de consistência: gap < 0,1%
- ✅ Discriminação nos bens críticos atualizada (imóveis, ações nominativas, controlada offshore se houver)
- ✅ Campos "pertencente ao Titular/Dependente" preenchidos
- ✅ Sem bens zumbi (0,00 → 0,00)
- ✅ Vara cível alimentandos sem ponto extra (🟡 só se houver alimentandos)
- ✅ Recibo declaração anterior preenchido

### FASE 9 — Backup + Entrega

**Duração estimada**: 30min

1. Backup `.DEC` em `documents/<ano>/`
2. Imprimir PDF da declaração
3. Submeter
4. Salvar comprovante de entrega
5. Anotar prazos de pagamento DARFs

---

## 2. Critérios de "pronto para submeter" (checklist final)

| # | Item | Critério |
|--:|------|----------|
| 1 | Cheque de consistência patrimonial | Gap < 0,1% do patrimônio |
| 2 | Totais Ficha 14 vs tabela mestra | Batem 100% |
| 3 | Lei 14.754 (se aplicável) | DARF = 15% × Crédito a Receber do ano (Bem novo) |
| 4 | Renda Variável (se houver operações) | Resultado mês com valor exato (nota corretagem) |
| 5 | Discriminação bens críticos | Atualizada (imóveis, ações nominativas, controlada offshore se aplicável) |
| 6 | Avisos e Erros do PGD | Zero |
| 7 | Bens com Titular preenchido | 100% |
| 8 | Bens zumbi (0→0) | Excluídos ou marcados intencionalmente |
| 9 | Recibo declaração anterior | Preenchido |
| 10 | Backup .DEC | Salvo em `documents/<ano>/` |

---

## 3. Listagem dos 17 erros materiais — referência

Erros materiais observados no ciclo de referência (Tipo C). Listados aqui para calibragem do próximo ciclo. Erros marcados 🟢 podem acontecer em qualquer perfil; 🟡 são típicos de perfis complexos:

| # | Erro | Aplicabilidade | Causa raiz | Mitigação |
|--:|------|---------------|------------|-----------|
| 1 | Confiar na pré-preenchida (CRI classificado errado como Cód 06 em vez de Cód 12) | 🟢 universal | Falta de cruzamento item-a-item | P3 reconciliação item-a-item |
| 2 | Confiar em informe do custodiante (FIP com rendimento inflado em ~R$ 2,7M) | 🟡 fundos | Sem hierarquia clara de fontes | P2 hierarquia + memória do fundo |
| 3 | Parc. Não Dedutível calculada por % médio (Ficha 11 Saúde) | 🟢 universal | Atalho sem validação | Sub-step 1.4 com extração por prestador |
| 4 | Reconciliação por agregados, não item-a-item | 🟢 universal | Etapa fraca | Fase 3 reconciliação |
| 5 | Parse em demanda, não exaustivo | 🟢 universal | Sem disciplina inicial | Fase 2 parse exaustivo |
| 6 | PTAX placeholder até o final | 🟡 exterior | Item invisível no checklist | P6 |
| 7 | Sem tabela mestra linha-PGD ↔ bem | 🟢 universal | Numeração interna PGD só visível na hora | P7 + Fase 6 |
| 8 | Draft de preenchimento confiou na pré (Ficha 11) | 🟢 universal | Contradição interna | P2 hierarquia |
| 9 | Passo-a-passo de preenchimento parou no meio | 🟢 universal | Não foi executado até o fim | Fase 6 obrigatória |
| 10 | Valorização PGBL fora do cheque de consistência | 🟢 universal (se tiver PGBL) | Não tratou PGBL como patrimônio | P10 |
| 11 | Dois fundos parecidos confundidos | 🟡 fundos | CNPJs diferentes ignorados | P3 + atenção a CNPJ |
| 12 | Nome de fundo trocado (pré vs informe) | 🟢 universal | Aceitar nome da pré sem checar | P2 + nome do informe oficial |
| 13 | Saldo de banco digital avaliado errado | 🟢 universal | Leu só uma parte do informe | P4 parse exaustivo |
| 14 | DARFs duplicados (inventou dois quando havia um) | 🟢 universal | Inventou sem checar declaração anterior | P12 |
| 15 | Saúde/educação como linha extra no cheque (double counting) | 🟢 universal | Conceito errado | P5 fórmula correta |
| 16 | FMP-FGTS marcado para declarar | 🟢 universal | Sem conhecer regra | P11 |
| 17 | Stock grants tratados de forma inconsistente (3 tentativas) | 🟡 stock grants | Sem orientação jurídica clara | P8 |

---


---

## 4. Notas operacionais — decisões padrão (template)

Cada usuário deve preencher suas próprias decisões irrevogáveis no início do ciclo. Estrutura sugerida:

### Decisões irrevogáveis (não mudam ano a ano — registrar 1 vez)
- **Lei 14.754 (se aplicável)**: regime opaco vs transparência fiscal — IRREVOGÁVEL após primeira opção
- **Filhos/Dependentes**: definir tratamento (dependente vs alimentando vs nenhum)
- **Modelo IRPF**: completa vs simplificada — escolher conforme deduções esperadas
- **Restituição**: PIX (com chave preferida) vs conta bancária
- **Conta de pagamento/débito automático**

### Dados estáveis (atualizar se houver mudança)
- Endereço, ocupação, telefones, e-mail
- Dependentes/Alimentandos com CPFs
- Vínculos PJ ativos
- Participações empresariais
- Imóveis com custo histórico fixo
- Acordo judicial de pensão (número CNJ + Vara + Comarca + Data)

### Padrões do ciclo (registrar em decisões aplicáveis)
- Cheque de consistência em regime CAIXA
- Bens 0→0 fora da declaração
- Informes precedem pré-preenchida (mas memória do fundo precede informe)

---

## 5. Sumário executivo

**Para qualquer ciclo IRPF**:

1. Iniciar Fase 0 em **janeiro/fevereiro** (após pré-preenchida estar disponível, geralmente a partir de fim de fevereiro)
2. Solicitar consolidador/family office em **fevereiro** (🟡 só se houver — assim que tiver fechamento 31/12)
3. Custodiantes/informes em **fevereiro-março**
4. Parse exaustivo em **abril**
5. Preenchimento em **maio**
6. Entrega: **até final de maio** (verificar prazo oficial RFB do exercício)

**Para perfil Tipo S** (CLT + dependentes + conta bancária + imóvel), o cronograma comprime: 1-3 dias bastam, com o material chegando em poucos PDFs (informe empregador + informes bancários + extrato plano de saúde + comprovante escola).

**Princípios que mais poupam tempo** (universais):
- P2 Hierarquia de fontes (informe oficial > pré-preenchida)
- P3 Reconciliação item-a-item
- P4 Parse exaustivo no início
- P13 Plano de saúde como fonte primária para dedutíveis
- P16 Batches pequenos com self-review
- P17 STATUS.md como save game

**Para perfis Tipo C**, adicionar:
- P1 Family Office primeiro
- P8 Stock grants com orientação jurídica
- P9 Lei 14.754 (4 componentes claros)

Esses princípios sozinhos podem economizar 60-70% do esforço de um ciclo IRPF complexo.

---

## 6. Exemplo de execução simplificada — perfil Tipo S

Para ilustrar que o plano-mestre **funciona para perfis simples** (sem ativar módulos opcionais), eis uma execução resumida para perfil Tipo S:

**Perfil**: CLT em uma empresa, 1 conta corrente Itaú, 1 poupança Itaú, 1 imóvel próprio (já declarado em ciclos anteriores), 2 filhos como dependentes, plano de saúde Bradesco, escola particular, PGBL Itaú.

**Fases compridas**:
- **Fase 0 (manuais)**: 1-2 horas — ler resumo do Manual RFB + Perguntão nas seções relevantes
- **Fase 0.5 (destilação)**: 30 min — apenas seções 2, 3, 4, 5, 7, 8 do template (pular Lei 14.754, RV intensa)
- **Fase 1 (coleta)**: 1 dia — 5-7 PDFs (informe empregador, informes Itaú, extrato Bradesco, comprovante escola, informe PGBL)
- **Fase 2 (parse)**: 2 horas — ler todos os PDFs, extrair valores
- **Fase 3 (reconciliação)**: 1 hora — tabela com 5-10 linhas (CC, poupança, imóvel, dependentes, fonte pagadora)
- **Fase 4 (cheque consistência)**: 30 min — salário líquido + IRRF − gastos ≈ ΔPatrimônio
- **Fase 5 (simulação)**: 30 min — completa vs simplificada, decisão restituição
- **Fase 6 (tabela mestra)**: 30 min — 5 linhas mapeadas
- **Fase 6.5**: skip (não vai usar automação)
- **Fase 7 (preenchimento)**: 2 horas — importar pré, ajustar item-a-item, lançar Ficha 11
- **Fase 8 (pente fino)**: 1 hora — Verificar Avisos e Erros + cheque final
- **Fase 9 (entrega)**: 30 min

**Total**: 1-3 dias. Sem ativar nenhum dos princípios opcionais (P1, P8, P9). Os princípios universais (P2-P7, P10-P17) são aplicados em escala compatível com o perfil.
