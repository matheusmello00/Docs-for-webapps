# CODE_STYLE.md — Estilo de Código

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** garantir que todo o código pareça escrito pela mesma pessoa. Consistência vale mais que preferência pessoal: siga estas regras mesmo que você escreveria diferente.

## 1. Linguagem e ferramentas
- **Linguagem(ns):** [PREENCHER — ex.: TypeScript (strict), Python 3.12]
- **Formatador:** [PREENCHER — ex.: Prettier com as configurações do repositório]
- **Linter:** [PREENCHER — ex.: ESLint]
- **Regra:** código só é entregue formatado e sem erros de lint

## 2. Nomenclatura
| Elemento | Convenção | Exemplo |
|---|---|---|
| Arquivos | [PREENCHER — ex.: kebab-case] | [PREENCHER] |
| Componentes | [PREENCHER — ex.: PascalCase] | [PREENCHER] |
| Funções e variáveis | [PREENCHER — ex.: camelCase, verbos para funções] | [PREENCHER] |
| Constantes | [PREENCHER — ex.: UPPER_SNAKE_CASE] | [PREENCHER] |
| Booleanos | prefixo is/has/can | `isLoading`, `hasError` |

- Nomes descritivos: nada de `data`, `temp`, `x`, `handleClick2`
- [PREENCHER — idioma dos nomes: inglês no código, português na interface? Defina aqui]

## 3. Estrutura do código
- **Tamanho de função:** [PREENCHER — ex.: até ~40 linhas; acima disso, quebrar]
- **Uma responsabilidade por arquivo/função**
- **Ordem dentro do arquivo:** [PREENCHER — ex.: imports → tipos → componente → helpers]
- **Imports:** [PREENCHER — ordem e uso de aliases, ex.: `@/components/...`]

## 4. Padrões obrigatórios
- [PREENCHER — ex.: "componentes funcionais com hooks; sem classes"]
- [PREENCHER — ex.: "toda chamada de API passa pela camada services/"]
- [PREENCHER — ex.: "erros tratados com try/catch e mensagem amigável; nunca catch vazio"]
- **Tipagem:** [PREENCHER — ex.: "sem `any`; tipos explícitos em props e retornos de API"]

## 5. Padrões proibidos
- [PREENCHER — ex.: "sem console.log em código entregue"]
- [PREENCHER — ex.: "sem código comentado morto; apagar"]
- [PREENCHER — ex.: "sem números mágicos; usar constantes nomeadas"]
- Não duplicar lógica: extrair para função/componente reutilizável

## 6. Comentários e documentação
- Comentar o **porquê**, não o **o quê** (o código já diz o quê)
- [PREENCHER — ex.: "funções públicas de services têm docstring curta"]
- TODOs só com contexto: `// TODO(nome): o que falta e por quê`

## 7. Git e commits
- **Formato de commit:** [PREENCHER — ex.: Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`]
- **Branches:** [PREENCHER — ex.: main protegida; trabalho em feature/<nome>]
- Um commit = uma mudança lógica; mensagens no imperativo

## 8. Exemplo de referência
```[PREENCHER — linguagem]
[PREENCHER — cole aqui um trecho curto que represente o estilo ideal do projeto: um componente ou função bem escrita]
```

---

## Regras para o agente de IA
1. Antes de escrever código, leia este arquivo e um arquivo existente parecido — copie o estilo dele.
2. Rode o formatador e o linter antes de entregar. Código com erro de lint não está pronto.
3. Siga a nomenclatura e os padrões das seções 2–5 sem exceção. Na dúvida entre dois estilos, use o que já existe no projeto.
4. Não refatore código fora do escopo da tarefa. Mudanças de estilo em massa só quando pedidas.
5. Se encontrar código que viola estas regras na área que está editando, corrija apenas o trecho tocado e avise.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um tech lead definindo o guia de estilo de um projeto novo. Preencha o CODE_STYLE.md abaixo com convenções claras, modernas e fáceis de seguir para a stack indicada.

Contexto: [COLE AQUI: stack do projeto (do ARCHITECTURE.md), tamanho da equipe (ex.: "só eu + IA"), e qualquer preferência — ex.: "código em inglês, interface em português"]

Preencha: formatador e linter com configurações recomendadas, tabela de nomenclatura com exemplos, regras de estrutura (tamanho de função, ordem no arquivo, imports), padrões obrigatórios e proibidos específicos da stack, política de comentários, formato de commits e branches. Termine com um exemplo de código curto que sirva de referência visual do estilo.
```
