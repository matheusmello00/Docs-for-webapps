# DECISIONS.md — Decisões registradas

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** guardar o que já foi decidido e por quê, para não discutir a mesma coisa toda semana — nem com a equipe, nem com a IA. Este é o único lugar onde decisões vivem; outros documentos apenas apontam para cá.

## DEC-001 — [Título da decisão] · [AAAA-MM-DD]
- **Problema:** [o que precisava ser decidido]
- **Escolhemos:** [a decisão]
- **Descartamos:** [alternativas e por quê]
- **Custo da decisão:** [o que essa escolha torna mais difícil ou caro]
- **Revisitar quando:** [condição que justificaria reabrir, ou "não revisitar"]

## DEC-002 — [Título da decisão] · [AAAA-MM-DD]
- **Problema:** [o que precisava ser decidido]
- **Escolhemos:** [a decisão]
- **Descartamos:** [alternativas e por quê]
- **Custo da decisão:** [o que essa escolha torna mais difícil ou caro]
- **Revisitar quando:** [condição, ou "não revisitar"]

> Decisão revertida não se apaga: cria-se uma nova entrada que a substitui e marca-se a antiga como "substituída por DEC-XXX".

---

## Regras para o agente de IA
1. Antes de propor mudar algo já decidido, leia este arquivo e cite a decisão afetada.
2. Toda decisão relevante tomada durante o trabalho ganha uma entrada aqui, no mesmo commit.
3. Nunca reverta uma decisão registrada sem aprovação explícita do responsável pelo projeto.
4. Se um pedido conflitar com uma decisão vigente, aponte o conflito antes de executar.

---

## Prompt de preenchimento (cole numa IA)
```
A partir do PRD.md e do ARCHITECTURE.md já preenchidos, extraia as decisões já tomadas (stack, banco, autenticação, escopo, modelo de dados) e registre cada uma no DECISIONS.md abaixo, no formato DEC-001, DEC-002..., com problema, escolha, alternativas descartadas, custo da decisão e condição para revisitar.

Produto: [COLE AQUI O PRD E O ARCHITECTURE PREENCHIDOS]

Não invente decisões que não estejam nos documentos: liste separadamente as decisões importantes que ainda estão em aberto.
```
