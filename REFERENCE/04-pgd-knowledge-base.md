---
data: AAAA-MM-DD
finalidade: conhecimento estrutural sobre o Programa Gerador de Declaração (PGD) — telas, fichas, campos, atalhos, quirks
exercicio_referencia: 2026 (versão PGD 1.3) — atualizar quando RFB lançar nova versão
---

# PGD Knowledge Base — Programa Gerador IRPF

> Conhecimento estrutural sobre o software oficial da Receita Federal (Programa Gerador de Declaração — PGD). Foco em layout, navegação, campos, validações automáticas e comportamentos não-óbvios. Não substitui o Manual de Preenchimento RFB do exercício (ver [`06-fontes-oficiais.md`](06-fontes-oficiais.md)).

---

## 1. Convenções (versão coberta)

- **Versão de referência**: PGD 1.3 (exercício 2026, ano-cal 2025)
- **Plataformas**: Windows, macOS, Linux (executável Java)
- **Tipo de arquivo da declaração**: `.DEC` (binário próprio do PGD)
- **Local padrão de instalação macOS**: `/Applications/IRPF<ano>/` (Windows: `C:\Arquivos de Programas RFB\Programa IRPF<ano>\`)
- **Pasta de dados**: `~/ProgramasRFB/IRPF<ano>/` (declarações salvas, cópias de backup, dados importados)

Cada exercício gera um PGD novo. As fichas e seus campos podem mudar a cada ano — sempre validar contra a versão mais recente.

---

## 2. Mapa de navegação

### 2.1. Barra superior (botões globais)

| Botão | Função | Observação |
|-------|--------|------------|
| Nova | Cria nova declaração | |
| Abrir | Abre `.DEC` existente | |
| Fechar | Fecha declaração atual | |
| Excluir | Apaga declaração | Confirmação obrigatória |
| Importar Dados da Declaração de <ano-1> | Importa o `.DEC` do exercício anterior | Trabalho inicial do ciclo |
| **Importar Declaração Pré-Preenchida** | Baixa pré da RFB via gov.br | Requer login |
| **Entregar Declaração** | Transmite à RFB | ⚠ NÃO acionar até validação final |
| Imprimir | Gera PDF da declaração | Local — não envia à RFB |
| **Verificar Avisos e Erros** | Executa validações | Rodar várias vezes durante o ciclo, e SEMPRE antes de transmitir |
| Calculadora | Calculadora simples | |
| Ajuda | Manual integrado | |

### 2.2. Menu lateral esquerdo — ordem real das fichas

Há quatro blocos lógicos no menu lateral. A ordem dentro de cada bloco é fixa:

**Bloco 1 — Fichas da Declaração** (preenchimento principal):

1. Ident. do Contribuinte
2. Espólio (raramente usada)
3. Saída (Comunicação de Saída Definitiva do País)
4. Dependentes
5. Alimentandos
6. Herdeiros/Meeiro
7. Rend. Trib. Receb. de Pessoa Jurídica
8. Rend. Trib. Recebidos de PF/Exterior
9. Rendimentos Isentos e Não Tributáveis
10. Rendimentos Sujeitos à Tributação Exclusiva/Definitiva
11. Rendimentos Tributáveis de PJ (Imposto com Exigibilidade Suspensa)
12. Rendimentos Recebidos Acumuladamente
13. Imposto Pago/Retido
14. **Pagamentos Efetuados**
15. Doações Efetuadas
16. Doações Diretamente na Declaração (ECA + Pessoa Idosa)
17. **Bens e Direitos**
18. Dívidas e Ônus Reais
19. Doações a Partidos Políticos e Candidatos
20. Importações
21. Verificar Avisos e Erros

**Bloco 2 — Atividade Rural** (subfichas: Brasil / Exterior).

**Bloco 3 — Ganhos de Capital**: Bens Imóveis, Direitos/Bens Móveis, Participações Societárias, Moedas em Espécie. Inclui botão "Importação GCAP".

**Bloco 4 — Renda Variável**:
- Operações Comuns / Day-Trade — Titular / Dependentes
- Operações em FII ou Fiagro — Titular / Dependentes

**Bloco 5 — Resumo da Declaração**:
- **Cálculo do Imposto** (onde fica o PIX — não em Identificação!)
- Rendimentos Tributáveis e Deduções
- Outras Informações

### 2.3. Atalhos úteis

| Ação | Atalho macOS | Atalho Windows |
|------|---|---|
| Salvar declaração | Cmd+S | Ctrl+S |
| Verificar Avisos e Erros | acessível pelo botão da barra | idem |
| Gravar Cópia (.DEC) | Menu Ferramentas → Gravar Cópia | idem |
| Importar pré-preenchida | Menu Importações → Pré-Preenchida | idem |

---

## 3. Ficha a ficha — campos e comportamentos

### Ficha 1 — Identificação do Contribuinte

**Seções**:

1. Tipo de declaração
   - Original | Retificadora (radio)
   - **Nº do recibo da última declaração entregue** (texto numérico, 12 dígitos sem pontos no campo, exibido com pontos no PDF)
2. Dados do Contribuinte: nome, data de nascimento, indicador de doença grave/deficiência (checkbox), Raça/Cor (dropdown), alteração cadastral (Sim/Não), cônjuge (Sim/Não), residente no exterior em ano-base (Sim/Não), CPF cônjuge, data de residência
3. Endereço: Brasil/Exterior (radio), Tipo (Avenida/Rua/etc.), Logradouro, Número, Complemento, Bairro/Distrito, UF, Município (dropdown), CEP, DDD+Telefone fixo, DDD+Celular (campos separados!), E-mail, CPF do procurador residente no Brasil
4. Ocupação Principal: Natureza da ocupação (dropdown 1-99), Ocupação principal (código + descrição), Registro profissional, Processo Digital

**Botões da ficha**: Importar Dados do Carnê-Leão | OK | Cancelar | Ajuda | Consulta CEP | Lista de ocupações principais

**⚠ Pegadinha**: Telefone e Celular têm campos DDD SEPARADOS do número — não preencher tudo junto.

**⚠ Onde NÃO fica o PIX**: o PIX não está na Identificação. Está em Resumo da Declaração → Cálculo do Imposto.

---

### Ficha 2 — Dependentes

**Estrutura**: tabela com colunas Item, Cód., Nome, Data de Nascimento, CPF, **Total de dedução com dependentes** (calculado).

**Botões**: Novo | Editar | Excluir | Ajuda (Editar/Excluir desabilitados sem seleção).

**Campos por dependente**:
- Código de dependência (filho, cônjuge, pai/mãe, etc.) — dropdown
- Nome, CPF, data de nascimento
- **"Dependente mora com o titular da declaração?"** Sim/Não — campo importante quando há custódia compartilhada
- Raça/Cor

**Validação automática**: aplica a dedução padrão por dependente. O total da dedução aparece no resumo.

**Mensagem informativa do PGD**: "Ao incluir dependentes, devem ser informados rendimentos, bens, direitos, dívidas e pagamentos correspondentes."

---

### Ficha 3 — Alimentandos

**Pré-requisito**: existir decisão judicial, acordo homologado judicialmente OU escritura pública. Mesada informal NÃO conta.

**Campos**:
1. Checkbox "Estou ciente de que os alimentandos informados devem se enquadrar nos requisitos acima"
2. Tabela: Item, Nome, Residente (Brasil/Exterior), Data de Nascimento, CPF
3. **Informações sobre a decisão judicial**:
   - Número do processo judicial — máscara CNJ (`NNNNNNN-DD.AAAA.J.TR.OOOO`, ou variação)
   - **Vara cível** — texto curto (ex.: "8a", "8ª", "8A") — sensível a formato
   - Comarca — texto
   - UF — dropdown
   - Data da decisão judicial — DD/MM/AAAA

**⚠ Pegadinhas conhecidas**:
- Processo CNJ sem o `-DD` (dígitos verificadores) após o número-base: validação CNJ falha.
- Vara cível com ponto extra ("8A." vs "8A"): pode causar warning. Manter formato curto sem ponto final.
- O texto da Vara é livre (sem dropdown) — propenso a erros de digitação.

**Diferença Alimentando × Dependente**: alimentandos NÃO entram na soma de dependentes — têm tratamento separado (pensão dedutível em ficha própria, não na Ficha Pagamentos Cód 30).

---

### Ficha 4 — Rendimentos Tributáveis Recebidos de Pessoa Jurídica

**Estrutura**: duas abas — "pelo Titular" / "pelos Dependentes".

**Colunas da tabela**:
- Nome da fonte pagadora
- CNPJ
- Rendimentos recebidos de pessoa jurídica (valor anual)
- Contribuição previdenciária oficial (INSS retido pela fonte)
- Imposto retido na fonte (IRRF)
- 13º salário (rendimento bruto)
- IRRF sobre 13º salário

**Botões**: Novo | Editar | Excluir | Ajuda.

**Validação**: o PGD soma os totais automaticamente e os exibe em Resumo da Declaração → Rendimentos Tributáveis.

**Regra de ouro**: manter valores idênticos aos do informe oficial DIRF da fonte pagadora. Divergência precisa ser corrigida no informe (não na declaração) ou justificada formalmente.

---

### Ficha 5 — Rendimentos Tributáveis Recebidos de PF/Exterior

**Quando usar**: honorários pagos por pessoa física, aluguéis recebidos de PF, rendimentos do exterior tributados na pessoa física.

**Pré-requisito implícito**: Carnê-Leão recolhido mensalmente (DARF 0190) ao longo do ano.

**Botão extra**: "Importar Dados do Carnê-Leão" — puxa os dados do app/portal Carnê-Leão Web da RFB se o contribuinte usou.

---

### Ficha 6 — Rendimentos Isentos e Não Tributáveis

**Estrutura**: tabela única com sub-categorias por código:
- 09. Lucros e dividendos recebidos (de PJ brasileira)
- 12. Rendimento de caderneta de poupança
- 13. Bolsa de estudo / pesquisa (quando isenta)
- 14. Indenização por rescisão de contrato de trabalho / FGTS
- 18. Incorporação de reservas ao capital / bonificações em ações
- 26. Restituição de IR de exercícios anteriores
- 99. Outros (variação cambial em conta corrente não remunerada no exterior, etc.)

**Colunas**: Beneficiário (Titular/Dependente/Alimentando), CPF, CNPJ da Fonte Pagadora, Nome da Fonte Pagadora, Valor.

**⚠ Pegadinha**: para rendimento sem fonte pagadora identificável (ex.: variação cambial em conta no exterior), manter campo "CNPJ da Fonte Pagadora" **em branco** — não inventar.

---

### Ficha 7 — Rendimentos Sujeitos à Tributação Exclusiva/Definitiva

**Sub-categorias por código** (mais comuns):

- **06**. Rendimentos de aplicações financeiras (CDB, fundos, LCI/LCA, debêntures comuns, etc.)
- **09**. 13º salário
- **10**. Juros sobre Capital Próprio (JCP)
- **12**. Rendimentos de aplicações em renda fixa isentas (CRI, CRA, LCI, LCA específicas) — confusão comum, ver `05-truques-e-armadilhas.md` Armadilha 5
- **99**. Outros

**Colunas**: Beneficiário, CPF, CNPJ da Fonte Pagadora, Nome, Valor.

**Cálculo Lei 14.754**: para fundos sob CVM 175 e bens no exterior com tributação anual a 15%, o PGD pode gerar automaticamente uma linha em Ficha 7 com valor calculado a partir dos campos preenchidos no Item de Bem da controlada offshore (campos "Aplicação Financeira" / "Lucros e Dividendos"). Verificar se a linha aparece após preencher o bem.

---

### Ficha 11 — Pagamentos Efetuados

**Códigos principais** (validar contra Manual RFB do exercício):

| Cód | Descrição |
|----:|-----------|
| 01 | Médicos no Brasil |
| 10 | Despesas com instrução no Brasil |
| 11 | Dentistas no Brasil |
| 12 | Psicólogos no Brasil |
| 17 | Hospitais, clínicas e laboratórios no Brasil |
| 21 | Advogados |
| 26 | Plano de saúde |
| 30 | Pensão alimentícia (atenção — geralmente vai em ficha SEPARADA, ver Armadilha 8 em `05-truques-e-armadilhas.md`) |
| 36 | Previdência complementar (PGBL) |
| 50 | Outros pagamentos |

**Colunas**: Cód., Nome do beneficiário, CPF/CNPJ do beneficiário, Valor pago, Parc. não dedutível, Descrição.

**Agrupamentos automáticos**: o PGD exibe os pagamentos agrupados por pessoa (Titular / cada Dependente / cada Alimentando). A escolha do campo "atribuição" (Titular/Dependente/Alimentando) muda a posição do registro no agrupamento.

**Cap educação por pessoa**: validação automática contra o limite anual por pessoa (ver Armadilha 6 em `05-truques-e-armadilhas.md`).

**Parcela não dedutível**: usado para registrar parte de uma despesa que foi reembolsada por plano de saúde (cobrado − reembolsado = dedutível). Calcular por PRESTADOR (não % médio agregado).

---

### Ficha 14 — Bens e Direitos

A ficha mais complexa do PGD. Estrutura:

**Pergunta inicial**: "Possui perdas a compensar de acordo com a Lei nº 14.754, de 2023 (art. 9º)?" — Sim/Não.

**Tabela principal** com colunas:
- Item (numeração interna do PGD — ver P7 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md))
- Grupo (01-09, ver [`01-codigos-fichas-irpf.md`](01-codigos-fichas-irpf.md))
- Código (depende do grupo)
- Discriminação (texto longo — há limite de caracteres, confirmar no exercício)
- Situação em 31/12/ANO-1
- Situação em 31/12/ANO-base
- País (Brasil ou código de país estrangeiro)

**Campos dinâmicos por código** (subfichas que aparecem ao abrir o Item):

- Bem com usufruto (Sim/Não)
- "Bem ou direito pertencente ao" (Titular / Dependente / Alimentando)
- CPF (do titular do bem)
- CNPJ ou CNPJ do Fundo (quando aplicável)
- Banco / Agência / Conta (para contas e aplicações bancárias)
- Negociados em Bolsa (Sim/Não) — para ações
- Código de Negociação (ticker B3) — para ações listadas
- **Campos Lei 14.754** (para bens no exterior — código 99 do grupo aplicável, e fundos sob CVM 175): "Aplicação Financeira (R$)" e "Lucros e Dividendos (R$)"

**Botões da ficha**: Novo | Editar | Excluir | Ajuda. Botão "Repetir valores" disponível em alguns contextos (replica saldo do ano anterior).

**⚠ Numeração interna (P7)**: ao importar a pré-preenchida ou os dados do exercício anterior, o PGD atribui um número de Item próprio a cada bem (pode diferir da numeração da declaração do ano anterior). Capturar essa numeração IMEDIATAMENTE — vai virar o ID de trabalho durante todo o ciclo.

**⚠ Bens no exterior (País ≠ Brasil)**: campos extras aparecem no formulário do Item. Saldo deve ser inserido em BRL com conversão pela PTAX do exercício.

**⚠ Reclassificação de bens**: se um bem importado da pré-preenchida estiver com grupo/código errado, o PGD pode pedir confirmação ao salvar. Reclassificar antes de validar.

---

### Renda Variável → Operações Comuns / Day-Trade

**Estrutura**: tabelas MENSAIS (JAN a JUN, JUL a DEZ — dois grids separados).

**Linhas (mercados)** por mês:
- Mercado à Vista — Ações
- Mercado à Vista — Ouro
- Mercado de Opções — Ações / Ouro / Fora de bolsa / Outros
- Mercado Futuro — Dólar dos EUA / Índices / Juros / Outros
- Mercado a Termo — Ações / Ouro / Outros
- Resultado líquido do mês (calculado)
- Base de cálculo do imposto (calculado)
- Alíquota do imposto (15% comum, 20% day-trade)
- **IR fonte (Lei nº 11.033/2004) no mês** — IRRF "dedo-duro"
- **IR fonte (Lei nº 11.033/2004) a compensar** — saldo acumulado

**Compensação de prejuízos**: pode ser feita com ganhos futuros da MESMA categoria (operações comuns × day-trade são separadas). Sem prazo de validade.

**Onde o IR retido aparece no Resumo**: em Outras Informações como "Total do imposto retido na fonte (Lei nº 11.033/2004)". Pode aparecer como 0,00 na ficha de Cálculo do Imposto mesmo quando há saldo a compensar — conferir no Resumo.

---

### Renda Variável → Operações em FII ou Fiagro

Ganho de capital de 20% sem isenção mensal, independentemente do valor de alienação. Tabela mês a mês similar à de Operações Comuns / Day-Trade.

---

### Resumo da Declaração → Cálculo do Imposto

**É aqui que fica o PIX** (não em Identificação!).

**Seções**:

1. **Opção pela Tributação** (radio Por Deduções Legais / Por Desconto Simplificado)
   - O PGD calcula AMBAS automaticamente e exibe qual gera menor imposto / maior restituição
2. **Imposto devido** (calculado): Base de cálculo, Imposto devido, Dedução de incentivo, Imposto devido RRA, Alíquota efetiva, Total
3. **Imposto pago** (calculado): IRRF Titular, IRRF Dependentes, Carnê-Leão, Imposto complementar, Imposto pago no exterior, IRRF Lei 11.033/2004, IRRF RRA, Total
4. **Imposto a Restituir** OU **Imposto a Pagar** (resultado)
5. **Informações bancárias**:
   - Banco / Agência / Conta / Operação / DV
   - **Checkbox "Pix (a chave será o CPF do titular da declaração)"** — quando marcado, desabilita os outros campos
   - Contas pré-cadastradas (dropdown)
6. **Transmitir com certificação digital** (checkbox)

**Botões**: Comparativo | Ajuda.

**⚠ Pegadinha**: o PIX exige que o CPF do titular esteja cadastrado como chave PIX em uma conta de sua titularidade (não cônjuge, não terceiro).

---

### Resumo da Declaração → Rendimentos Tributáveis e Deduções

Tela CONSOLIDADA (sem lançamento). Mostra:

1. **Rendimentos Tributáveis**: PJ titular, PJ dependentes, PF/Exterior titular, PF/Exterior dependentes, Acumuladamente titular, Acumuladamente dependentes, Atividade Rural, TOTAL.
2. **Deduções**: Previdência oficial, Previdência oficial RRA, Previdência complementar PGBL, Dependentes, Instrução, Médicas, Pensão alimentícia judicial, Pensão por escritura pública, Pensão judicial RRA, Livro caixa, TOTAL.

Útil para conciliação patrimonial e para validar se as deduções foram capturadas.

---

### Resumo da Declaração → Outras Informações

Tela CONSOLIDADA mostrando:

1. **Evolução Patrimonial**: Bens em 31/12/ANO-1 e 31/12/ANO-base; Dívidas em 31/12/ANO-1 e 31/12/ANO-base.
2. **Outras Informações**: Rendimentos Isentos, Rendimentos Exclusivos, IR com exigibilidade suspensa, Depósitos judiciais, Imposto pago sobre Ganhos de Capital, IR sobre GC moeda estrangeira, Total IRRF Lei 11.033/2004, Imposto pago sobre Renda Variável, Doações políticas, IR a pagar GC moeda estrangeira, IR diferido GC, IR devido GC, IR devido renda variável, IR devido GC moeda estrangeira.

Esta é a tela de referência para o cheque de consistência patrimonial (ΔBens + Dívidas = Renda − Saídas em caixa).

---

## 4. Comportamentos do PGD (importantes)

### 4.1. Importação da pré-preenchida

**Passos**:
1. Menu "Importações" → "Pré-Preenchida" (ou botão "Importar Declaração Pré-Preenchida")
2. Autenticação via gov.br (precisa de conta nível Prata ou Ouro)
3. PGD baixa e cruza os dados; abre tela com dados a importar
4. Confirmar importação → PGD popula as fichas automaticamente

**O que a pré-preenchida traz** (varia por exercício — verificar nota oficial):
- Identificação completa (do CPF/cadastro)
- Dependentes (do exercício anterior, se mantidos)
- Rendimentos tributáveis PJ (DIRFs das fontes pagadoras)
- Rendimentos isentos (dividendos PJ, JCP, distribuições)
- Rendimentos exclusivos (aplicações financeiras com IRRF)
- Pagamentos efetuados (saúde via Receita Saúde, educação parcial, etc.)
- Bens e Direitos (parcial — só os que a RFB cruza com bases de terceiros)
- IRRF Renda Variável (a partir do exercício 2026)
- DARFs Carnê-Leão pagos
- E-Social (empregados domésticos)

**O que a pré-preenchida NÃO traz**:
- Detalhes que dependem de você (discriminação, conta-corrente exterior, custo histórico ajustado)
- Bens novos que a RFB ainda não cruzou
- Pagamentos a alimentandos
- Distribuições de fundos sem DIRF emitida

### 4.2. Quirks conhecidos (lições de execução real)

- **Bens "zumbi" 0→0**: bens com saldo 0,00 nos dois anos consecutivos são fantasmas — a pré-preenchida frequentemente os importa de exercícios passados. Excluir antes de transmitir.
- **Bens novos criados em branco**: se você inicia "Novo" no Item e cancela sem preencher, pode ficar um item zerado sem discriminação. Excluir.
- **Campo "Lucros e Dividendos > Valor Recebido" vazio vs 0,00**: equivalentes na prática, mas preferir `0,00` explícito para evitar warnings.
- **Vara cível com ponto extra**: "8A." vs "8A" — pode causar validação visual. Manter sem ponto final.
- **Discriminação tem limite de caracteres** (varia por exercício, geralmente 512+). Resumir descrições longas.
- **Bem com PTAX desatualizada**: PGD não valida automaticamente se o saldo em BRL é coerente com o PTAX de 31/12 — responsabilidade do contribuinte.
- **Campo "Aplicação Financeira" do PGD do bem offshore NÃO deve receber aporte de capital** — inflaria a base Lei 14.754 incorretamente. Aportes elevam apenas o saldo do bem na linha "Situação em 31/12". Ver P9 em [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md).

### 4.3. Validações automáticas (Verificar Avisos e Erros)

O botão "Verificar Avisos e Erros" roda:

- CPF válido (algoritmo dos dígitos verificadores) — dependentes, alimentandos, beneficiários
- CNPJ válido — fontes pagadoras
- Processo CNJ — formato 20 dígitos com pontuação correta
- Cap educação por pessoa
- Limite PGBL (12% renda tributável bruta)
- Cálculo automático do Cód 12 Lei 14.754 (quando aplicável)
- Coerência ΔPatrimônio × Renda × Saídas — emite aviso (não erro) quando há gap
- Soma de dependentes/alimentandos compatível com pagamentos
- Tabela progressiva aplicada corretamente

**⚠ Erros bloqueiam transmissão. Avisos não bloqueiam** — mas devem ser revisados.

### 4.4. Backup e versionamento

- **Gravar Cópia (.DEC)**: Menu Ferramentas → Gravar Cópia. Salva snapshot.
- **Recomendação**: gravar cópia ao final de cada fase do ciclo (parse / reconciliação / preenchimento / revisão). Nomear com data: `IRPF-<ano>-<fase>-<DDMMM>.DEC`.

---

## 5. Senhas comuns de PDFs de informes

Estratégia padrão (em ORDEM) para abrir PDFs protegidos por senha:

1. **Senha vazia** (algumas instituições não protegem; testar primeiro)
2. **CPF cheio** (11 dígitos sem pontuação, ex.: `01234567890`)
3. **4 primeiros dígitos do CPF**
4. **5 primeiros dígitos do CPF**
5. **6 primeiros dígitos do CPF**
6. **8 dígitos centrais do CPF** (mais comum em alguns bancos)
7. **Data de nascimento** (DDMMAAAA)
8. **`qpdf --password=... --decrypt`** como último recurso (instalar via `brew install qpdf` no macOS)
9. **OCR via ocrmypdf** se o PDF não tem texto extraível

Algumas instituições enviam a senha por e-mail/SMS separadamente — verificar inbox antes de tentar combinação.

---

## 6. Importação da pré-preenchida — fluxo completo

1. Abrir PGD
2. Importar Dados da Declaração de <ano-1> (recupera bens, dependentes, etc. do exercício anterior)
3. Importar Declaração Pré-Preenchida (login gov.br)
4. **CAPTURAR a numeração interna que o PGD atribuiu aos bens** (P7) — vai virar ID de trabalho
5. Validar fichas item-a-item contra informes oficiais (não confiar cegamente)
6. Excluir bens fantasmas (0→0)
7. Corrigir classificações erradas (Cód errado, fonte trocada)
8. Adicionar bens ausentes (novos do ano)
9. Atualizar saldos 31/12 do ano-base
10. Salvar cópia (`-pos-import.DEC`)

---

## 7. Verificação final antes de transmitir

Checklist obrigatório:

- [ ] Rodar "Verificar Avisos e Erros" — todos os erros corrigidos; avisos revisados e justificados
- [ ] Conferir Resumo → Cálculo do Imposto: imposto a pagar/restituir coerente
- [ ] Conferir Resumo → Rendimentos e Deduções: totais batendo com informes
- [ ] Conferir Resumo → Outras Informações: ΔPatrimônio coerente com cheque de consistência
- [ ] Pagamentos efetuados sem CPF/CNPJ → preenchidos
- [ ] PIX configurado (se aplicável) com chave CPF do titular
- [ ] Bens 0→0 excluídos
- [ ] Cópia .DEC final salva
- [ ] Cópia da declaração impressa (PDF) salva para arquivo

Após transmissão, salvar:
- Recibo (.PDF) gerado pelo PGD
- DARF (se imposto a pagar)
- Cópia `.DEC` final transmitida

---

## Páginas vinculadas

- [`00-plano-mestre.md`](00-plano-mestre.md) — playbook de 10 fases para o ciclo IRPF
- [`01-codigos-fichas-irpf.md`](01-codigos-fichas-irpf.md) — códigos de Grupos / Códigos da Ficha 14
- [`02-licoes-aprendidas.md`](02-licoes-aprendidas.md) — 17 princípios (P1-P17)
- [`03-glossario.md`](03-glossario.md) — termos
- [`05-truques-e-armadilhas.md`](05-truques-e-armadilhas.md) — insights táticos
- [`06-fontes-oficiais.md`](06-fontes-oficiais.md) — onde buscar quando há dúvida
