---
data: AAAA-MM-DD
ciclo: IRPF [ANO-EXERCÍCIO]
finalidade: reconciliação item-a-item de Bens (P3 do plano-mestre)
---

# Tabela Mestra de Bens — Reconciliação para Preenchimento

> Esta tabela é usada na **Fase 6 do plano-mestre** (tabela mestra de preenchimento). Cada linha representa UM bem com a verdade reconciliada entre as fontes (P2: consolidador > memória fundo > informe custodiante > pré-preenchida).
>
> Preencher ANTES de abrir o PGD. Quando abrir o PGD, atualizar a coluna "# PGD" com a numeração interna que o programa atribui.

## Estrutura da tabela

| # decl. anterior | # PGD | Discriminação curta | Grupo | Código | Localização | CNPJ | Saldo 31/12/[N-1] | Saldo 31/12/[N] | Fonte da verdade | Ação | Notas |
|:---:|:---:|---|:---:|:---:|:---:|---|---:|---:|---|---|---|

### Legenda da coluna "Ação"
- ✅ **MANTER** — bem já correto na pré-preenchida, não tocar
- 🔧 **EDITAR** — bem existe mas valor/discriminação precisa ajuste
- ➕ **ADICIONAR** — bem novo, não está na pré-preenchida
- ❌ **EXCLUIR** — bem fantasma (0→0) ou foi indevidamente importado pela pré
- ⚠ **CONFIRMAR** — falta info para decidir; pendência

### Legenda da coluna "Fonte da verdade"
- 🥇 **Consolidador** (family office, se houver)
- 🥈 **Memória do fundo/administrador** (para fundos que distribuíram/resgataram)
- 🥉 **Informe oficial do custodiante** (banco/corretora)
- 4️⃣ **Pré-preenchida** (apenas como apoio, nunca como source of truth)

---

## Tabela exemplo (preencher com seus bens)

| # ant. | # PGD | Discriminação | Grupo | Cód | Loc. | CNPJ | 31/12/[N-1] | 31/12/[N] | Fonte | Ação | Notas |
|:---:|:---:|---|:---:|:---:|:---:|---|---:|---:|---|---|---|
| 50 | TBD | Apto residencial — [endereço resumido] | 01 | 11 | 105 | — | 1.000.000,00 | 1.000.000,00 | 🥉 escritura | ✅ MANTER | Custo histórico fixo |
| 25 | TBD | Veículo — [modelo/ano] | 02 | 01 | 105 | — | 100.000,00 | 100.000,00 | 🥉 DUT | ✅ MANTER | Custo histórico fixo |
| 31 | TBD | [QTD] ações [TICKER] | 03 | 01 | 105 | [CNPJ_empresa] | X | Y | 🥉 escriturador | 🔧 EDITAR | Recálculo custo agregado |
| 51 | TBD | 100% quotas [EMPRESA_CONTROLADA_OFFSHORE] | 03 | 99 | 137 (Cayman) | — | X | Y (+ aporte) | 🥈 balanço offshore | 🔧 EDITAR | Atualizar discriminação Lei 14.754 |
| 9 | TBD | [FUNDO_EXCLUSIVO] FIF | 07 | [04 ou 14] | 105 | [CNPJ_fundo] | X | Y | 🥉 informe administrador | 🔧 EDITAR | Atenção classificação Lei 14.754 |
| (novo) | TBD | [TESOURO_DIRETO] | 04 | 02 | 105 | [CNPJ_custodiante] | 0,00 | Y | 🥉 informe banco | ➕ ADICIONAR | Aquisição no ano |
| 27 | — | CC [BANCO_X] (saldo zero antigo) | 06 | 01 | 105 | [CNPJ_banco] | 0,00 | 0,00 | — | ❌ EXCLUIR | Bem fantasma |
| 18 | TBD | [FIP_EXEMPLO] | 07 | 07 | 105 | [CNPJ_fundo] | X | Y | 🥈 memória administrador | 🔧 EDITAR | Discrepância informe corretora vs memória — investigar |

---

## Validações cruzadas obrigatórias

### Após preencher a tabela:

1. **Total 31/12/[N-1]** da tabela = Total bens declarados na declaração do ano anterior
   - Se diferente: identificar bens novos/excluídos e justificar
   
2. **Total 31/12/[N]** da tabela = Total bens esperado em 31/12 do ano-base
   - Deve fechar com o relatório do consolidador (family office), se houver
   
3. **Cada bem 🔧 EDITAR** tem fonte da verdade clara
   - Se a fonte é 🥉 informe e há discrepância com 🥈 memória do fundo, prevalece 🥈
   - Anotar a divergência no campo "Notas"
   
4. **Cada bem ➕ ADICIONAR** tem CNPJ, custódia, classificação fiscal definidos
   - Não adicionar com classificação incerta — investigar primeiro
   
5. **Cada bem ❌ EXCLUIR** tem justificativa (geralmente 0→0 fantasma ou duplicação na pré)

---

## Estrutura para anotar discriminações longas

Para bens com discriminação extensa (Lei 14.754, stock grants, mútuos conversíveis, etc.), use anexo:

### Anexo de Discriminações Reescritas

#### Bem # [X] — [NOME_DO_BEM]

**Discriminação atual (vinda da pré-preenchida ou declaração anterior)**:
```
[texto atual]
```

**Discriminação correta (a ser lançada)**:
```
[texto novo, com referência a informe oficial + memória de cálculo se aplicável]
```

**Justificativa da mudança**: [explicar por que a discriminação precisava ser reescrita]

---

## Como usar este template

1. Copie para `irpf/[ANO-EXERCICIO]/tabela-mestra-bens.md` no seu workspace
2. Liste TODOS os bens da declaração anterior na coluna "# ant."
3. Preencha as colunas conforme dados dos informes coletados na Fase 1
4. Para cada bem, defina fonte da verdade e ação
5. Quando abrir o PGD pela primeira vez (após importar pré-preenchida), preencha a coluna "# PGD"
6. Use como guia no preenchimento (Fase 7)
7. Faça self-review em batches de 2-4 itens (P16)
