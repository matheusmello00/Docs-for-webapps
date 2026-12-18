# ARCHITECTURE.md — Arquitetura Técnica

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** definir com o que o sistema é feito e onde cada coisa mora. Se uma decisão técnica não estiver aqui, ela não foi tomada — pergunte antes de escolher.

## 1. Visão geral
- **Tipo de aplicação:** [PREENCHER — ex.: web app SPA, site com API, app mobile]
- **Diagrama (texto):** [PREENCHER — ex.: "Browser → Frontend (React) → API (Node) → PostgreSQL; arquivos em storage S3"]
- **Ambientes:** desenvolvimento [PREENCHER] · produção [PREENCHER]

## 2. Stack tecnológica
| Camada | Tecnologia | Versão | Por quê |
|---|---|---|---|
| Frontend | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| Backend / API | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| Banco de dados | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| Autenticação | [PREENCHER] | — | [PREENCHER] |
| Hospedagem / deploy | [PREENCHER] | — | [PREENCHER] |
| Testes | [PREENCHER] | — | [PREENCHER] |

**Tecnologias proibidas / fora de cogitação:** [PREENCHER — ex.: "nada de jQuery; sem backend próprio na v1"]

## 3. Estrutura de pastas
```
[PREENCHER — árvore real do projeto, ex.:]
src/
  components/   # componentes de UI reutilizáveis
  pages/        # telas/rotas
  services/     # chamadas de API e regras de negócio
  hooks/        # hooks reutilizáveis
  utils/        # funções puras e helpers
  types/        # tipos compartilhados
tests/
docs/           # os 8 documentos deste pacote
```

## 4. Fluxo de dados
- **Como o frontend busca dados:** [PREENCHER — ex.: fetch via camada services, nunca direto no componente]
- **Gerenciamento de estado:** [PREENCHER — ex.: estado local + cache de servidor; sem Redux]
- **Validação:** [PREENCHER — onde e com o quê]
- **Tratamento de erros:** [PREENCHER — padrão de erro da API, o que o usuário vê]

## 5. API / integrações
| Integração | Para quê | Credencial fica onde |
|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER — ex.: variável de ambiente, nunca no código] |

- **Padrão de endpoints:** [PREENCHER — ex.: REST, /api/v1/...]
- **Formato de resposta:** [PREENCHER]

## 6. Variáveis de ambiente
| Variável | Obrigatória | Descrição |
|---|---|---|
| `[PREENCHER]` | sim/não | [PREENCHER] |

> Valores reais nunca entram no repositório. Manter um `.env.example` atualizado com os nomes (sem valores).

## 7. Deploy e operação
- **Como publicar:** [PREENCHER — comando/fluxo]
- **Branch de produção:** [PREENCHER]
- **Logs e monitoramento:** [PREENCHER]
- **Backup:** [PREENCHER]

## 8. Decisões técnicas registradas (ADR resumido)
> As decisões vivem em um único lugar: `docs/DECISIONS.md`. Aqui ficam só as decisões estruturais que **não se tocam** sem aprovação (stack, banco, autenticação), com link para o registro completo.
| Data | Decisão intocável | Registro em DECISIONS.md |
|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER — ex.: DEC-001] |

---

## Regras para o agente de IA
1. Use somente a stack da seção 2. Não adicione bibliotecas novas sem justificar e pedir aprovação; registre a decisão na seção 8.
2. Respeite a estrutura de pastas: cada arquivo novo nasce na pasta certa, com a responsabilidade certa (UI não chama API direto se a seção 4 proíbe, etc.).
3. Nunca coloque segredos no código. Use variáveis de ambiente e atualize o `.env.example`.
4. Se a tarefa exigir algo fora desta arquitetura, pare e proponha a mudança neste arquivo antes de implementar.
5. Mantenha este documento atualizado: mudou a arquitetura, atualize aqui no mesmo commit.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um arquiteto de software pragmático. Vou descrever um produto e você vai preencher o ARCHITECTURE.md abaixo com a arquitetura mais simples que resolve o MVP com qualidade — nada de over-engineering.

Produto: [COLE AQUI: o que é, funcionalidades do MVP (do PRD), número esperado de usuários, se precisa de login, de banco de dados, de pagamentos, e suas preferências/restrições — ex.: "quero custo zero no início", "só conheço JavaScript"]

Preencha: visão geral com diagrama em texto, stack completa com justificativa de cada escolha, estrutura de pastas comentada, fluxo de dados (busca, estado, validação, erros), integrações externas, variáveis de ambiente, deploy e uma tabela de decisões com alternativas descartadas. Para cada escolha, prefira a opção mais simples e popular. Liste também o que foi deliberadamente deixado de fora e por quê.
```
