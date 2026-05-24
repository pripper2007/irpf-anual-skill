---
data: AAAA-MM-DD
finalidade: 18 princípios (P1-P18) com explicação rápida + truques aprendidos + tipos comuns de erro
---

# Lições Aprendidas — 18 Princípios + Truques de Execução

Estes princípios foram destilados de mais de 30 horas de execução real de uma declaração IRPF complexa. Cada um corresponde a um tipo de erro material que pode ser evitado.

**Classificação por aplicabilidade**:
- 🟢 **Universal** — aplica a qualquer perfil (Tipo S, M ou C)
- 🟡 **Opcional** — só aplica se o perfil sinalizou ter o ativo/situação relevante

---

## P1 — Family Office / Consolidador é fonte PRIMÁRIA 🟡 OPCIONAL

> Aplica **apenas se** o usuário tem family office, contador ou consultor financeiro que consolida tudo.

Se você tem um consolidador, ELE é a fonte de verdade — não os informes individuais dos bancos.

Quando há discrepância entre o consolidador e um informe individual, investigar até resolver. Não assumir que o informe individual está certo.

**Aplicação prática**: solicitar PRIMEIRO o relatório anual do consolidador (patrimônio + gastos + impostos). Só depois ir buscar informes individuais — eles servem para validar e detalhar.

**Para perfil Tipo S/M sem consolidador**: pular este princípio. A fonte primária passa a ser o informe oficial do custodiante (P2).

---

## P2 — Hierarquia de fontes da verdade 🟢 UNIVERSAL

Em ordem DECRESCENTE de prioridade:

1. **Consolidador / Family Office** (visão total) — só se houver
2. **Memória de cálculo do fundo/administrador** (para fundos que distribuíram/resgataram) — só se houver fundos
3. **Informe oficial do custodiante** (banco, corretora) — sempre presente
4. **Pré-preenchida da Receita** (apenas como apoio, NUNCA source of truth)

**REGRA CENTRAL**: em qualquer divergência entre informe oficial e pré-preenchida, **INFORME VENCE**. A pré tem erros conhecidos (classificação, valor desatualizado, omissões, duplicações).

**Tipos de erro que essa hierarquia previne**:
- Informe do custodiante erra (ex.: inflação artificial do rendimento de um FIP — situação típica em fundos com distribuição)
- Pré-preenchida classifica errado (ex.: CRI como Cód 06 quando é Cód 12)
- Conflito entre custódias diferentes do mesmo papel

---

## P3 — Reconciliação ITEM A ITEM, nunca agregada 🟢 UNIVERSAL

**Cada bem da pré-preenchida e cada bem do informe oficial recebem linha própria na tabela de reconciliação.** Conferir: nome, CNPJ, valor, classificação.

**Por que isso importa**: reconciliação por totais agregados esconde erros materiais. Só ao olhar item-a-item você descobre que "Fundo X" da pré e "Fundo X" do informe têm CNPJs diferentes (eram dois fundos parecidos), ou que um valor de R$ 5M no informe era na verdade R$ 2,3M na realidade.

**Mesmo em perfil Tipo S**: comparar a linha do CC Itaú da pré vs informe oficial Itaú, da poupança vs informe, etc. — não confiar em totais.

---

## P4 — Parse EXAUSTIVO de TODOS os informes no início 🟢 UNIVERSAL

**Ler 100% dos PDFs/CSVs em `documents/<ano>/` na Fase de Parse — não esperar precisar.**

Erros que essa disciplina previne: descobrimentos tardios de bens não declarados (ex.: novo CDB, nova aplicação, fundo novo); descobrimentos tardios de classificações que precisam ajuste.

**Para perfil Tipo S**: pode ser apenas 3-5 informes. Ainda assim, ler TODOS antes de começar a preencher.

---

## P5 — Cheque de consistência patrimonial DESDE O INÍCIO 🟢 UNIVERSAL

Aplicar a identidade `ΔPatrimônio = Renda − Saídas em CAIXA` continuamente, não no final.

**Para perfil Tipo S**: salário líquido + IRRF do ano − gastos estimados (consumo + IPTU + escola + saúde + etc.) deve aproximar a variação do patrimônio entre 31/12 anterior e 31/12 atual.

**Threshold de alerta**:
- Gap < 0,1% do patrimônio: OK
- Gap 0,1-1%: investigar moderadamente
- Gap > 1%: erro material — investigar até resolver

---

## P6 — Índices oficiais e calendário RFB no checklist desde o dia 1 🟢 UNIVERSAL

Buscar logo:
- Tabela progressiva IRPF do exercício (universal)
- Cap educação, cap dependente, limite PGBL (12%) (universal)
- IPCA, IGP-M acumulados (para validar valorizações) (universal)
- Prazo de entrega, vencimento DARFs (universal)
- **PTAX 31/12 venda do ano-base** (BCB Sisbacen) — 🟡 opcional, só se tiver ativos em moeda estrangeira

Não deixar como placeholder até o final.

---

## P7 — Tabela mestra "linha PGD ↔ bem ↔ informe origem" ANTES de abrir o programa 🟢 UNIVERSAL

Ao abrir o PGD pela primeira vez (após importar pré-preenchida), capturar a numeração interna e fixar como ID dos bens em todo o ciclo. Antes disso, trabalhar com numeração da declaração anterior + tabela de mapeamento.

**Para perfil Tipo S** com 4-5 bens: tabela de 5 linhas, mas vale o princípio.

---

## P8 — RSU, Matching, Stock Grants: orientação jurídica POR ESCRITO ANTES do preenchimento 🟡 OPCIONAL

> Aplica **apenas se** houver stock grants (RSU, Matching, ESOP, vesting, etc.).

Para qualquer stock grant/RSU/Matching/ESOP, pedir orientação POR ESCRITO ao departamento jurídico/RH da empresa. Diferentes empresas tratam diferente. Não inventar tratamento fiscal.

Tipicamente:
- RSU = renda do trabalho no momento do vesting, custo = valor de mercado no vesting
- Matching = transação mercantil, custo zero, dilui custo histórico (varia por empresa)
- Confirmar SEMPRE com jurídico da empresa por escrito

**Para perfis Tipo S/M sem stock grants**: pular este princípio.

---

## P9 — Lei 14.754: clareza desde o início sobre 4 componentes 🟡 OPCIONAL

> Aplica **apenas se** houver controlada offshore ou ativos no exterior sujeitos à Lei 14.754/2023.

A Lei 14.754 tem 4 componentes que se confundem:

1. **Saldo do bem (controlada offshore)**: custo histórico em BRL + aportes
2. **Crédito de dividendos a receber (bem separado)**: lucro do ano apurado em BRL
3. **Aporte de capital no ano**: NÃO é renda — é só transferência do caixa para o bem
4. **Imposto Lei 14.754**: 15% × lucro, integra o saldo IRPF (não é DARF separado)

Campo "Aplicação Financeira" do PGD do bem offshore NÃO deve receber o aporte. Aportes apenas elevam o saldo do bem na linha "Situação em 31/12".

**Decisão irrevogável**: regime opaco vs transparência fiscal. Documentar uma vez e nunca mudar.

**Para perfis Tipo S/M sem exterior**: pular este princípio.

---

## P10 — PGBL é parte do patrimônio real, MESMO sem ir em Bens 🟢 UNIVERSAL

> Aplica se o usuário tem PGBL/VGBL — comum em todos os perfis.

PGBL/VGBL NÃO vai na ficha Bens (regra IRPF), MAS:
- O saldo acumulado faz parte do patrimônio real
- A valorização anual NÃO entra em Rendimentos (só tributa no resgate)
- No cheque de consistência, considerar valorização do PGBL como "entrada implícita"

**Aporte PGBL no ano**: vai em Pagamentos Dedutíveis (Ficha 11 Cód 36), limitado a 12% da renda tributável.

---

## P11 — Outras coisas que NÃO declaramos em Bens 🟢 UNIVERSAL

- FGTS comum (universal)
- **FMP-FGTS lastreado em FGTS** (Vale, Petrobras antigas) — atenção: pode aparecer indevidamente na pré-preenchida
- PGBL/VGBL (saldo)
- Sub-ativos de Fundos Exclusivos — declaramos o fundo agregado, não os sub-ativos (🟡 só se tiver fundo exclusivo)

Mapear esses para evitar confusão no cheque de consistência (entram no patrimônio real mas não na declaração).

---

## P12 — Documentar TODOS os DARFs pagos no ano-base 🟢 UNIVERSAL

Para o cheque de consistência, listar TODOS os DARFs pagos no ano:
- Saldo IRPF do ano anterior, quotas, datas de pagamento (universal — quase todos pagam algo)
- DARFs específicos (RV swing-trade, day-trade, carnê-leão) — 🟡 só se aplicar
- DARF Lei 14.754 — 🟡 só se aplicar

**Atenção**: o saldo IRPF + Lei 14.754 geralmente vem em UM único DARF no PGD (somados). Não inventar dois DARFs onde só houve um.

---

## P13 — Hierarquia para Pagamentos Dedutíveis (Ficha 11) 🟢 UNIVERSAL

### Saúde
1. **PRIMÁRIA — Extrato do plano de saúde** (captura TODOS os prestadores com reembolso específico por prestador)
2. **SECUNDÁRIA — NFS-e municipal** (apenas para descobrir prestadores avulsos sem passar pelo plano)
3. **TERCIÁRIA — Pré-preenchida** (validação cruzada)

### Educação
1. **PRIMÁRIA — Comprovante anual da escola** (listagem de mensalidades pagas)
2. **SECUNDÁRIA — Extrato bancário** (cross-check)
3. **TERCIÁRIA — Pré-preenchida**

⚠ Não calcular "Parc. Não Dedutível" por % médio. Buscar reembolso ESPECÍFICO por prestador no extrato do plano.

⚠ Cap educação por pessoa/ano — aplicar individualmente (consultar Manual RFB para valor do exercício).

---

## P14 — Pré-preenchida: 3 papéis válidos, NUNCA source of truth 🟢 UNIVERSAL

| Papel | Status |
|-------|--------|
| Source of truth | ❌ **NUNCA** |
| Ponto de partida operacional | ✅ OK (economiza ~80% do trabalho mecânico de input) |
| Detector de fontes pagadoras faltantes | ✅ OK (se aparece fonte na pré sem informe coletado, ir buscar) |
| Validação cruzada | ✅ OK (cada item: comparar pré vs informe; divergência → investigar) |

**REGRA CENTRAL** (vale para qualquer perfil): pré-preenchida é APENAS validação de existência de ativos/fontes — NUNCA base primária de valor ou classificação.

**Padrões conhecidos de erro da pré-preenchida**:
- Classificação fiscal errada (Cód 06 quando é Cód 12, etc.)
- Valor desatualizado (informe traz valor novo, pré ficou no antigo)
- Pagamentos incompletos (Receita Saúde traz só parte dos médicos)
- Bens fantasmas (0→0 de anos anteriores)
- Bens com valor zerado em 31/12/N quando deveria ter saldo
- Duplicação (bem aparece 2 vezes)
- Omissão de bens (alguns simplesmente não aparecem)

---

## P15 — Pré como "alarme de coleta incompleta" 🟢 UNIVERSAL

Para cada fonte pagadora que aparece na pré → check de "tenho informe oficial dessa fonte?". Se não tem → tarefa de coleta pendente. Aplicar a: PJ, bancos, corretoras, previdência, beneficiários de Pagamentos.

---

## P16 — Batches pequenos com self-review antes de output 🟢 UNIVERSAL

**Tamanho de batch**: 2-4 itens por vez, não 10+. Exceções: tabelas de referência estática (consulta, não análise).

**Self-review obrigatório**:
- Fazer o trabalho em rascunho mental
- Revisar item por item: "esse cálculo bate?", "esse CNPJ tá certo?", "essa classificação tem suporte no informe?"
- Marcar incertezas explicitamente
- SÓ ENTÃO apresentar ao usuário

**Se um batch deu erro, parar e investigar antes do próximo**: não acumular erros conceituais.

---

## P17 — STATUS sempre atualizado (sobrevive a perda de contexto) 🟢 UNIVERSAL

`STATUS.md` no diretório do ciclo, atualizado a cada checkpoint significativo. Funciona como save game.

**Quando atualizar**:
1. Ao fim de cada Fase — obrigatório
2. Ao tomar decisão material — obrigatório
3. Ao identificar achado material — obrigatório
4. Antes de pausar sessão — obrigatório
5. Ao receber input externo — obrigatório

Em sessão nova: **PRIMEIRA AÇÃO** é ler STATUS.md.

---

## P18 — Cheque de consistência em REGIME CAIXA, não competência 🟢 UNIVERSAL

O cheque `ΔPatrimônio = Renda − Saídas` precisa usar **regime CAIXA** (o que efetivamente entrou/saiu do bolso no ano-base), não regime de competência (o que foi devido).

**Implicações práticas**:

- **DARF saldo IRPF do ano anterior** (pago em quotas no ano-base) = saída de caixa do ano-base, mesmo sendo "referente" ao ano anterior. Entra como saída.
- **DARF Lei 14.754 e outros DARFs** pagos no ano-base = saídas de caixa do ano-base.
- **Pensão alimentícia**: dedutível APENAS no ano em que foi efetivamente paga (não no ano em que foi acordada/decretada). Atrasos vão no ano do pagamento.
- **Distribuições recebidas de fundos/offshore**: contam quando o dinheiro chega na conta, não quando foi declarado.
- **Aporte em PGBL** = saída de caixa (dinheiro saiu do bolso e virou saldo PGBL).

**Erro típico que P18 previne**: tratar o saldo IRPF do ano anterior como se fosse de competência do ano anterior — o que faz o gap aparecer enganosamente.

**Onde aplica**: Fase 4 (cheque de consistência) e Ficha 11 (Pagamentos).

---

## Truques aprendidos (execução prática)

Lições operacionais condensadas — coisas que economizam horas se você souber antes:

### Sobre a pré-preenchida

- **Pré é validação de existência, NUNCA base primária**: use a pré como uma lista do que EXISTE para você buscar informe oficial. Nunca confie em valores ou classificações dela.
- **Informe oficial precede pré-preenchida**: em qualquer divergência, informe vence. Sempre. Esta é a regra mais importante de toda a Skill.
- **Pré como alarme**: cada fonte/banco/corretora na pré que você NÃO TEM informe coletado = pendência ativa.

### Sobre fundos (se aplicável)

- **Memória de cálculo do fundo precede informe do custodiante**: para fundos que distribuíram ou resgataram no ano, peça a memória de cálculo do administrador. O informe do custodiante pode estar inflado ou errado.
- **Antipadrão "informe DIRF dobrado"**: fundos com resgate parcial + resgate total no mesmo ano às vezes geram DIRF dobrada na corretora (rendimento aparece >2x o real). Sintoma: informe da corretora muito acima da pré-preenchida agregada. Investigar com memória do administrador antes de aceitar valor inflado.
- **Sub-ativos de fundos exclusivos não declaram individualmente**: declare apenas o fundo agregado (1 linha em Bens), nunca os sub-ativos internos do fundo.

### Sobre Pagamentos Dedutíveis (Ficha 11)

- **Netting plano de saúde por prestador, NUNCA por % médio**: o reembolso do plano é específico por prestador. Buscar o valor de reembolso real (linha por linha no extrato), não calcular um percentual médio.
- **Cap de educação é por pessoa/ano**: aplicar individualmente para cada dependente/alimentando. Excedente vai em "Parc. Não Dedutível". Material escolar, uniforme, transporte e cursos livres NÃO são dedutíveis.
- **Receita Saúde traz só parte**: pré-preenchida via DIRF Receita Saúde geralmente é subconjunto. Não basta — precisa do extrato completo do plano.

### Sobre Bens

- **Bens 0→0 (fantasmas) saem da declaração**: bens com saldo zerado em dois anos consecutivos devem ser REMOVIDOS, mesmo se vierem na pré-preenchida.
- **FGTS/FMP-FGTS NÃO vai em Bens**: regra IRPF. Mas FMP-FGTS pode aparecer na pré-preenchida indevidamente — remover.
- **Bens novos criados em branco no PGD viram zumbis** (0,00→0,00 sem discriminação) — excluir antes de submeter.
- **Discriminação tem limite de caracteres**: para bens críticos, escrever discriminação concisa mas completa.

### Sobre o PGD

- **Tabela mestra "linha PGD ↔ bem" ANTES de abrir o programa**: capturar a numeração interna do PGD logo após importar a pré-preenchida (a numeração interna é diferente da numeração da declaração anterior).
- **Gravar Cópia (.DEC) cedo e frequente**: backup do estado do trabalho. Salvar `.DEC` em pasta do ciclo.
- **Verificar Avisos e Erros** (Ferramentas → Verificar): rodar antes de submeter. Resolver todos os avisos.
- **Importar pré-preenchida primeiro, depois corrigir**: importar economiza ~80% do input mecânico; corrigir item-a-item depois conforme hierarquia P2.

### Sobre cheque de consistência

- **ΔPatrimônio = Renda − Saídas (em CAIXA)**: fórmula simples. Não subtrair saúde/educação como linha extra — elas já estão dentro dos gastos totais.
- **PGBL: aporte é saída de caixa**: aporte sai do bolso (vira PGBL fora de Bens). Valorização PGBL é "entrada implícita" no patrimônio real.
- **Aporte em controlada offshore não é renda** (apenas eleva saldo do bem). Distribuição/dividendo SIM é renda.
- **Gap < 0,1% do patrimônio = OK**. Gap > 1% = erro material para investigar.

### Sobre Rendimentos PJ × PF (Ficha 4 vs Ficha 5)

- **Honorários de conselho podem vir PJ ou PF**: confirmar via DIRF / informe oficial antes de decidir Ficha 4 (PJ) ou Ficha 5 (PF + carnê-leão). Mesma fonte pagadora pode mudar de categoria entre anos.
- **Sinal de alerta**: se a pré-preenchida traz o rendimento mas a fonte pagadora é o conselho/comitê de uma empresa em que você atua → confirmar PJ vs PF antes de aceitar a categoria.

### Sobre processo de trabalho

- **Batches de 2-4 itens, nunca 10+**: análises grandes saturam contexto e introduzem erros nas últimas linhas.
- **Self-review antes de output**: rascunhar, revisar item por item, marcar incertezas, SÓ ENTÃO mostrar ao usuário.
- **STATUS.md como save game**: atualizar a cada checkpoint. Em sessão nova, primeira ação é ler STATUS.md.

---

## Tipos comuns de erro

Divididos em **universais** (todos os perfis podem cometer) vs **específicos de perfis complexos**.

### Erros universais (qualquer perfil)

| Categoria | Sintoma | Princípio |
|-----------|---------|-----------|
| Confiar na pré-preenchida sem cruzar | Importou a pré e submeteu — valores ou classificações erradas | P2, P14 |
| Reconciliação agregada | Conferiu só totais — erros item-a-item escaparam | P3 |
| Parse parcial dos informes | Descobriu bens/rendimentos novos tarde demais | P4 |
| Bens fantasmas (0→0) | Saldo zerado importado da pré ficou na declaração | P11, P14 |
| Cap educação não aplicado | Mensalidade integral declarada como dedutível | P13 |
| Netting saúde por % médio | Parc. Não Dedutível calculada por % agregado sobre o total | P13 |
| FMP-FGTS declarado | Tentou-se declarar em Bens — mas FMP-FGTS não declara | P11 |
| Saúde/educação contado duas vezes no cheque | Subtraiu como "linha extra" quando já está no consumo total | (fórmula do cheque) |
| DARF anterior tratado como competência | Saldo IRPF pago no ano-base não computado como saída de caixa do ano-base | P18 |
| Pensão alimentícia em ano sem pagamento | Tentou-se deduzir valor acordado, mas não foi efetivamente pago no ano | P18 |
| Honorários conselho PF vs PJ trocados | Mesma fonte ano anterior PJ → ano atual PF (ou vice-versa) — ficou na ficha errada | P3, P15 |
| Campos cirúrgicos Ficha 3 mal preenchidos | "Mora com titular" errado, CPF do alimentando ausente, número de processo truncado | (gap — ver §07-manual §4) |
| Bens declarados a valor de mercado | Confundir custo histórico com valor de mercado atual | (regra geral IRPF) |
| Numeração PGD perdida | Trabalho descrito por bem da declaração anterior, mas PGD usa outra numeração | P7 |
| Bens zumbi no PGD | Bem novo criado mas não preenchido (0,00→0,00 sem discriminação) | (quirk PGD) |
| Pagamentos Dedutíveis incompletos | Receita Saúde da pré não traz todos os médicos — declaração ficou curta | P13, P15 |
| Análise gigante sem revisão | Mostrar 10 bens errados ao usuário; ele descobre na auditoria | P16 |
| Context loss em sessão longa | Detalhes do trabalho perdidos quando contexto é compactado | P17 |

### Erros específicos de perfis complexos

| Categoria | Sintoma | Princípio |
|-----------|---------|-----------|
| Informe inflado (fundos) | Rendimento líquido declarado pelo custodiante muito acima do real (fundo de PE típico) | P2 (memória do fundo prevalece) |
| Eventos societários (incorporação/cisão/fusão) | Empresa antecessora desaparece, sucessora absorve quotas — gap entre saldo 31/12 anterior e 31/12 atual se não anotado | P3 + 07-manual §5 |
| Nome errado na pré (fundos) | Bem com nome ligeiramente diferente do informe oficial | P3 |
| Bens duplicados (fundos) | Mesmo fundo aparece 2x na pré com nomes ligeiramente diferentes | P3 |
| Sub-ativos de fundo exclusivo declarados | Cada sub-ativo do fundo exclusivo virou linha separada | P11 |
| Aporte tratado como renda | Aporte de capital em offshore aparecendo como Cód 12 Lei 14.754 | P9 |
| Variação cambial isenta sumindo | Valorização BRL→USD não declarada em Cód 99 da Ficha 6 | (regras Lei 14.754) |
| Stock grant tratado errado | Custo, momento de tributação, ou tipo de outorga interpretado errado | P8 |
| Lei 14.754 DARF separado falso | "Inventou-se" dois DARFs quando havia apenas um | P12 |
| PTAX como placeholder | Trabalhar com estimativa de PTAX por meses | P6 |
| Family office consultado só no final | Reconciliou com informes individuais e só recorreu ao consolidador tarde | P1 |
