# CHANGELOG.md — O que mudou em cada versão

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** uma linha por mudança, por versão. A IA lê este arquivo para saber o que há de novo desde a última vez — e o usuário também.

## [0.1.0] · [AAAA-MM-DD]
- **Novo:** [o que passou a existir]
- **Mudou:** [o que se comporta diferente]
- **Corrigido:** [o que estava quebrado e foi consertado]

## [0.0.1] · [AAAA-MM-DD]
- **Novo:** [primeira versão]

> Convenção: versão no formato `MAIOR.MENOR.CORREÇÃO` (ex.: 1.2.3). Entrada mais recente sempre no topo.

---

## Regras para o agente de IA
1. Toda mudança entregue ao usuário ganha uma linha aqui, na versão correspondente.
2. Escreva do ponto de vista de quem usa ("agora é possível exportar em PDF"), não do código ("refatorado o serviço de exportação").
3. Mudança que quebra compatibilidade é marcada como **Quebra:** e exige aprovação antes de publicar.

---

## Prompt de preenchimento (cole numa IA)
```
A partir do histórico de mudanças abaixo, organize o CHANGELOG.md no formato do template: versões em ordem decrescente, itens agrupados em Novo / Mudou / Corrigido, escritos do ponto de vista do usuário.

Mudanças: [COLE AQUI A LISTA DE MUDANÇAS, COMMITS OU NOTAS DA VERSÃO]

Se uma mudança quebrar compatibilidade (formato de dados, rota, comportamento esperado), marque-a como "Quebra:" e explique o impacto em uma linha.
```
