# Changelog

Todas as mudanças notáveis nesta Skill são documentadas aqui.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/), e o versionamento segue o padrão `<ano-exercicio>.<bump>` (ex.: 2026.1 = primeira versão para exercício IRPF 2026; 2027.1 = primeira versão atualizada para exercício 2027).

## [2026.2] — Versão pública inicial

**Data**: 2026-05-24

### Adicionado nesta versão (em relação a 2026.1 — versão interna draft)
- **P18 — Cheque de consistência em regime CAIXA** (novo princípio universal): DARFs, pensões, aportes contam quando o dinheiro saiu/entrou, não quando foram acordados
- `REFERENCE/04-pgd-knowledge-base.md` — mapa estrutural completo do PGD ficha-a-ficha (479 linhas)
- `REFERENCE/05-truques-e-armadilhas.md` — 11 truques táticos + 15 armadilhas + checklist de alertas (402 linhas)
- `REFERENCE/06-fontes-oficiais.md` — hierarquia de fontes oficiais + filosofia "Skill autossuficiente" (220 linhas)
- `REFERENCE/07-manual-irpf-embutido.md` — destilado do manual IRPF embutido, 19 seções cobrindo obrigatoriedade, dependentes, todos os códigos de Bens/Fichas/Pagamentos, Lei 14.754 completo, ganhos de capital, PGBL/VGBL, aluguéis, educação, saúde, cheque de consistência, padrões de erro (572+ linhas)
- `STRESS-TEST-REPORT.md` — relatório de stress test com caso real (15/17 erros materiais preveníveis pelos princípios)
- Tom geral refatorado: **Tipo S como default**, módulos opcionais (P1, P8, P9) só ativam quando o perfil sinaliza
- Cobertura de gaps detectados: validações cirúrgicas Ficha 3 (Alimentandos/Dependentes), eventos societários extraordinários (incorporação/cisão/fusão), antipadrão "informe DIRF dobrado", honorários conselho PF vs PJ, pensão alimentícia em regime caixa
- Quadro inicial no checklist: estimativa por perfil (Tipo S 5-8 PDFs / Tipo M 10-25 / Tipo C 30+)
- Exemplo concreto de execução Tipo S no SKILL.md (CLT + 4 bens + 2 dependentes = ciclo de 1-3 dias)

### Conteúdo herdado de 2026.1
- `SKILL.md` — manifesto da Skill com fluxo de 5 rounds
- `README.md` — instruções de instalação e disclaimer
- `REFERENCE/00-plano-mestre.md` — plano completo de execução (Fases 0-9 + 18 princípios)
- `REFERENCE/01-codigos-fichas-irpf.md` — referência rápida de códigos
- `REFERENCE/02-licoes-aprendidas.md` — 18 princípios destilados + truques + tipos comuns de erro
- `REFERENCE/03-glossario.md` — glossário de termos técnicos
- `TEMPLATES/STATUS.md`, `checklist-documentos.md`, `tabela-mestra-bens.md`

### Origem
Destilada de mais de 30 horas de execução real de declaração IRPF complexa (perfil Tipo C com offshore controlada, family office, fundos exclusivos, stock grants) durante o ciclo IRPF 2026 (ano-base 2025). Validada via stress test contra a declaração final entregue (15/17 erros materiais preveníveis pelos princípios da Skill). Todas as referências pessoais foram sanitizadas — bancos e instituições públicas mantidos como exemplos genéricos.

### Limitações conhecidas
- Pensado para usuários que já entregaram pelo menos UMA declaração antes (não é tutorial para primeira declaração)
- Demo educacional — sem garantia de manutenção contínua pelos autores
- Manual de Preenchimento RFB do exercício prevalece sobre esta Skill em caso de divergência

---

## Roadmap (não comprometido)

### [2027.1] — Atualizações para exercício IRPF 2027 (a fazer)

Provável necessidade de atualização para incorporar:
- **Lei 15.270/2025** — IRPFM 10% sobre dividendos (entra em vigor exercício 2027)
- **LC 224/2025** — JCP 17,5% (entra em vigor exercício 2027)
- Atualizações da tabela progressiva (se houver)
- Mudanças no Manual RFB do exercício 2027
- Eventuais novas categorias de bens introduzidas pela CVM 175 (Resp Limitada, classes)

### Possíveis melhorias futuras

- Exemplos de personas (Tipo S, M, C) com casos sanitizados completos
- Adaptação para Computer Use (automação do PGD)
- Versão Skill empacotada para Claude Code separadamente (atualmente é universal)
- Integração com MCP servers (filesystem, pdftotext)
- Inglês (se houver demanda internacional)

---

## Como contribuir

Esta Skill é open source. Caso identifique:
- Erro factual sobre regras IRPF
- Código incorreto na Ficha referência
- Termo desatualizado
- Princípio que falhou em um caso real seu

Abra uma issue ou pull request no repositório. Para mudanças anuais, prefira aguardar o release do manual RFB do exercício para versão consolidada.

---

## Notas legais

Versão 2026.2 — distribuída sob [MIT License](LICENSE).

NÃO substitui contador ou consultor fiscal profissional. As regras IRPF mudam anualmente — sempre consultar Manual de Preenchimento Oficial RFB e Perguntão IRPF do exercício corrente.

Uso por sua conta e risco. Os autores não se responsabilizam por declarações entregues incorretamente.
