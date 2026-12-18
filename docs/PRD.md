# PRD.md — Product Requirements Document

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** definir o que o produto é, para quem é, o que resolve e o que fica de fora. É a fonte da verdade do produto. Nenhuma funcionalidade entra no código se não estiver aqui ou for aprovada e registrada aqui.

## 1. Visão do produto
- **Nome do produto:** [PREENCHER]
- **Em uma frase:** [PREENCHER — ex.: "Um app de agendamento para clínicas confirmarem consultas sem trocar mensagens o dia todo"]
- **Problema que resolve:** [PREENCHER]
- **Por que agora:** [PREENCHER]

## 2. Público-alvo
- **Usuário primário:** [PREENCHER — perfil, contexto, nível técnico]
- **Usuário secundário:** [PREENCHER ou "nenhum"]
- **Quem NÃO é o público:** [PREENCHER]

## 3. Objetivos e métricas de sucesso
| Objetivo | Métrica | Meta | Como medir |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## 4. Escopo do MVP
### 4.1 Dentro do escopo (must have)
- [ ] [PREENCHER — funcionalidade 1, descrita como comportamento do usuário]
- [ ] [PREENCHER — funcionalidade 2]
- [ ] [PREENCHER — funcionalidade 3]

### 4.2 Fora do escopo (explicitamente)
- [PREENCHER — o que a IA NÃO deve construir, mesmo que pareça óbvio]
- [PREENCHER]
- [PREENCHER]

### 4.3 Depois do MVP (backlog futuro)
- [PREENCHER]

## 5. Jornadas principais do usuário
1. **Jornada 1 — [NOME]:** [PREENCHER passo a passo: entra → faz X → vê Y → conclui Z]
2. **Jornada 2 — [NOME]:** [PREENCHER]
3. **Jornada 3 — [NOME]:** [PREENCHER]

## 6. Regras de negócio
- **RN-01:** [PREENCHER — regra objetiva e testável]
- **RN-02:** [PREENCHER]
- **RN-03:** [PREENCHER]

## 7. Requisitos não funcionais
- **Performance:** [PREENCHER — ex.: telas principais carregam em < 2s]
- **Dispositivos:** [PREENCHER — desktop/mobile, navegadores]
- **Idiomas:** [PREENCHER]
- **Acessibilidade:** [PREENCHER — ex.: WCAG AA]
- **Disponibilidade:** [PREENCHER]

## 8. Critérios de aceite do MVP
- [ ] [PREENCHER — condição verificável]
- [ ] [PREENCHER]
- [ ] [PREENCHER]

## 9. Decisões e questões em aberto
| Data | Decisão / questão | Status |
|---|---|---|
| [PREENCHER] | [PREENCHER] | [decidido / em aberto] |

---

## Regras para o agente de IA
1. Leia este arquivo antes de propor ou escrever qualquer código.
2. Nunca implemente algo que esteja na seção 4.2 (fora do escopo) ou que não apareça no escopo sem perguntar antes.
3. Se um pedido conflitar com este PRD, aponte o conflito e peça confirmação antes de prosseguir.
4. Ao concluir uma funcionalidade, marque o item correspondente e registre a decisão na seção 9.
5. Não invente métricas, usuários ou regras de negócio. O que não estiver aqui, pergunte.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um Product Manager sênior. Vou descrever um produto e você vai preencher o PRD.md abaixo de forma completa, objetiva e sem inventar fatos que eu não tenha dado — onde faltar informação, escreva [A CONFIRMAR] e liste as perguntas no final.

Descrição do produto: [COLE AQUI A DESCRIÇÃO DO SEU PRODUTO: o que é, para quem, problema que resolve, funcionalidades imaginadas e o que ele NÃO deve fazer]

Preencha todas as seções: visão, público-alvo (incluindo quem não é público), objetivos com métricas mensuráveis, escopo do MVP dividido em dentro/fora/depois, 3 jornadas principais passo a passo, regras de negócio numeradas e testáveis, requisitos não funcionais e critérios de aceite verificáveis. Seja específico: nada de "fácil de usar" sem dizer como isso será medido.
```
