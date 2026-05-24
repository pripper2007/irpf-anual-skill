---
data_ultima_atualizacao: AAAA-MM-DD
fase_atual: 0
status_geral: aguardando_inicio
ciclo: IRPF [ANO-EXERCÍCIO] (ano-base [ANO-CALENDÁRIO])
---

# STATUS — IRPF [ANO]

> **Este arquivo é o save game do ciclo IRPF** (P17 do plano-mestre). Deve ser atualizado a cada checkpoint significativo.
>
> Em sessão nova ou após perda de contexto, **a primeira ação** é ler este arquivo para saber onde paramos.
>
> **Nota**: campos opcionais abaixo (PTAX, family office, stock grants, Lei 14.754) só são relevantes se aplicáveis ao seu perfil. Para perfil Tipo S (simples), a maioria dos campos opcionais pode ser deixada em branco ou marcada "não aplica".

## Onde paramos
[descrição curta — 2-3 linhas — do que foi feito na última sessão e onde paramos]

## Próximo passo
[ação específica e imediata para o próximo turno de trabalho]

## Bloqueios ativos
- [item bloqueante 1 + o que precisa para destravar]
- [...]

## Decisões tomadas neste ciclo (ainda não em registro permanente)
- [decisão 1]
- [decisão 2]

## Achados ainda não documentados
- [achado 1 que ainda não virou nota em referência ou em outputs]

## Dados de input recebidos (P0b do plano)

> Marcar "não aplica" para os inputs opcionais que não fazem parte do seu perfil.

- [ ] **I1 PTAX 31/12/[ANO-BASE] venda** 🟡 (só se houver exterior): confirmado/pendente/não aplica — valor
- [ ] **I2 Family Office/consolidador** 🟡 (só se houver consolidador): confirmado/pendente/não aplica — link
- [ ] **I3 Memórias fundos com distribuições** 🟡 (só se houver fundos com distribuição): confirmado/pendente/não aplica
- [ ] **I4 Stock grant — orientação jurídica POR ESCRITO** 🟡 (só se houver RSU/Matching/ESOP): confirmado/pendente/não aplica
- [ ] **I5 Decisões irrevogáveis** 🟢 universal: revisado/pendente
- [ ] **I6 Senhas conhecidas de PDFs** 🟢 universal: confirmado/pendente

## Cheque de consistência atual
- ΔPatrimônio medido: R$ X
- ΔPatrimônio esperado: R$ Y
- Gap absoluto: R$ Z
- Gap relativo: W%
- Status: **verde** (<0,1%) | amarelo (0,1-1%) | vermelho (>1%)

## Pendências por Fase

| Fase | Status | Notas |
|------|--------|-------|
| 0 — Preparação macro | pendente | |
| 0.5 — Estudo manuais oficiais | pendente | |
| 1 — Coleta exaustiva | pendente | |
| 2 — Parse exaustivo | pendente | |
| 3 — Reconciliação item-a-item | pendente | |
| 4 — Foto inicial + Consistência | pendente | |
| 5 — Simulação imposto | pendente | |
| 6 — Tabela mestra preenchimento | pendente | |
| 6.5 — PGD Knowledge Base (opcional) | pendente | |
| 7 — Preenchimento PGD | pendente | |
| 8 — Pente fino final | pendente | |
| 9 — Entrega | pendente | |

## Lista de tasks ativas (espelho do gerenciador de tasks)
[copiar lista de tasks ativas do gerenciador (Claude tasks, TODO list, etc.), manter sincronizado]

## Notas para próxima sessão
[contexto importante, links, decisões a confirmar com o usuário, etc.]

---

## Histórico de atualizações deste STATUS

| Data | Fase ao final | Resumo da sessão |
|------|---------------|------------------|
| AAAA-MM-DD | Fase X | [descrição curta] |

---

## Como usar este template

1. Copie este arquivo para `irpf/[ANO-EXERCICIO]/STATUS.md` no seu workspace
2. Preencha cabeçalho YAML e seções no início do ciclo
3. **Atualize** a cada checkpoint significativo:
   - Ao final de cada Fase
   - Ao tomar decisão material
   - Ao identificar achado material
   - Antes de pausar a sessão
   - Ao receber input externo (PTAX, relatório consolidador, etc.)
4. Trate como save game — em sessão nova, primeira ação é ler este arquivo
