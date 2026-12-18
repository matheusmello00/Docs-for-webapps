# TESTING.md — Estratégia de Testes

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** definir o que nunca pode falhar e como provamos que funciona. Funcionalidade sem teste nos itens críticos não está pronta — está apenas escrita.

## 1. O que nunca pode falhar (fluxos críticos)
1. [PREENCHER — ex.: "usuário consegue entrar e ver somente os próprios dados"]
2. [PREENCHER — ex.: "o cálculo principal produz o resultado correto"]
3. [PREENCHER — ex.: "salvar e recarregar mantém os dados"]
4. [PREENCHER]

> Cada item desta lista precisa de teste automatizado. Se um deles quebrar, nada mais importa.

## 2. Níveis de teste
| Nível | Ferramenta | O que cobre | Quando rodar |
|---|---|---|---|
| Unitário | [PREENCHER — ex.: Vitest] | Funções puras, cálculos, regras de negócio | A cada mudança |
| Integração | [PREENCHER] | API + banco, serviços combinados | Antes de entregar |
| E2E (ponta a ponta) | [PREENCHER — ex.: Playwright] | Jornadas críticas do usuário | Antes de publicar |
| Manual | Checklist (seção 5) | Visual, responsivo, acessibilidade | Antes de publicar |

## 3. O que testar, por tipo de código
- **Cálculos e regras de negócio:** teste unitário obrigatório, incluindo casos de borda (zero, vazio, máximo, valores inválidos)
- **Validações:** cada regra de validação tem um teste que prova que ela rejeita o inválido e aceita o válido
- **Permissões e isolamento (obrigatório):** teste que prova que o usuário A não acessa, edita nem exclui dados do usuário B — incluindo trocar o id na URL/rota (IDOR), usar link compartilhado de outro workspace e chamar a API direto sem passar pela interface. Cada papel da tabela do SECURITY.md ganha pelo menos um teste de "pode" e um de "não pode"
- **Interface:** [PREENCHER — ex.: testes de componente para estados: loading, vazio, erro, sucesso]
- **Não precisa testar:** [PREENCHER — ex.: "textos estáticos, estilos puramente visuais"]

## 4. Convenções
- **Onde os testes moram:** [PREENCHER — ex.: `tests/` espelhando `src/`, ou `*.test.ts` ao lado do arquivo]
- **Nome do teste:** descreve comportamento — "retorna erro quando o email é inválido", não "teste1"
- **Estrutura:** preparar → executar → verificar (arrange/act/assert)
- **Dados de teste:** [PREENCHER — factories/fixtures; nunca dados reais de produção]
- **Cobertura mínima:** [PREENCHER — ex.: "regras de negócio 100%; projeto ≥ 70%"]

## 5. Checklist manual pré-publicação
- [ ] Jornadas críticas da seção 1 executadas do início ao fim
- [ ] Telas principais em mobile e desktop
- [ ] Estados de loading, vazio e erro visíveis e corretos
- [ ] Formulários: envio válido, inválido e duplo clique
- [ ] [PREENCHER — itens específicos do produto]

## 6. Comandos
| Ação | Comando |
|---|---|
| Rodar todos os testes | `[PREENCHER]` |
| Rodar testes de um arquivo | `[PREENCHER]` |
| Cobertura | `[PREENCHER]` |

## 7. Quando um teste falha
1. Não apague nem desative o teste para "passar"
2. Descubra se o erro está no código ou no teste; corrija a causa
3. Se o comportamento mudou de propósito, atualize o teste e registre o motivo

---

## Regras para o agente de IA
1. Toda regra de negócio nova ou alterada vem com teste unitário no mesmo commit.
2. Antes de entregar qualquer mudança, rode a suíte completa e reporte o resultado (quantos passaram/falharam).
3. Nunca entregue com teste falhando sem avisar explicitamente qual e por quê.
4. Bug corrigido ganha um teste que reproduz o bug — para ele nunca voltar.
5. Testes dos fluxos críticos (seção 1) são intocáveis: se um falhar, pare e investigue antes de qualquer outra coisa.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um especialista em qualidade de software. Vou descrever um produto e você vai preencher o TESTING.md abaixo com uma estratégia de testes enxuta e focada no que realmente importa.

Produto: [COLE AQUI: descrição e funcionalidades do MVP — idealmente cole o PRD.md preenchido, com as regras de negócio e jornadas. Informe também a stack (do ARCHITECTURE.md)]

Preencha: a lista do que nunca pode falhar (derive das jornadas e regras de negócio), ferramentas por nível de teste adequadas à stack, o que testar por tipo de código com exemplos concretos deste produto (incluindo casos de borda dos cálculos e testes de permissão entre usuários), convenções de nome e estrutura, checklist manual pré-publicação específico e os comandos. Priorize poucos testes bem escolhidos nos fluxos críticos em vez de cobertura genérica.
```
