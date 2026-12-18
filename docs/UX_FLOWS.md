# UX_FLOWS.md — Percursos do usuário

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** descrever o que o usuário faz, passo a passo, antes de desenhar as telas. Primeiro o caminho, depois as telas — assim não nascem telas soltas que não se encaixam.

## Percurso 1 — [NOME, ex.: criar a primeira reserva]
- **Começa em:** [tela/entrada]
- **Termina em:** [tela/resultado]
- **Quem faz:** [papel do usuário]

1. [passo — o que o usuário faz e o que vê]
2. [passo]
3. [passo]

- **Enquanto carrega:** [o que aparece]
- **Se falhar:** [o que aparece e como tentar de novo]
- **Primeira vez, sem dados:** [o que aparece e qual ação é sugerida]

## Percurso 2 — [NOME]
- **Começa em:** [tela/entrada]
- **Termina em:** [tela/resultado]
- **Quem faz:** [papel do usuário]

1. [passo]
2. [passo]
3. [passo]

- **Enquanto carrega:** [o que aparece]
- **Se falhar:** [o que aparece e como tentar de novo]
- **Primeira vez, sem dados:** [o que aparece e qual ação é sugerida]

> Repita o bloco para cada percurso principal do PRD. Percurso crítico (ver TESTING.md) precisa de todos os estados preenchidos.

---

## Regras para o agente de IA
1. Nenhuma tela nova sem um percurso que passe por ela. Tela órfã não entra.
2. Implemente os estados de carregando, falha e vazio exatamente como descritos aqui.
3. Se um passo exigir uma decisão que não está neste documento nem no PRD, pare e pergunte.
4. Mudou o percurso, atualize este documento na mesma mudança.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um UX designer. A partir das jornadas do PRD.md já preenchido, detalhe o UX_FLOWS.md abaixo: para cada percurso principal, tela inicial e final, passos numerados do ponto de vista do usuário e os três estados obrigatórios (carregando, falha com caminho de recuperação, primeira vez sem dados).

Produto: [COLE AQUI O PRD PREENCHIDO]

Seja concreto: cada passo diz o que o usuário faz e o que ele vê. Marque com [A CONFIRMAR] qualquer passo que dependa de uma decisão ainda não tomada.
```
