# API.md — Contrato da API

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** definir como o frontend e o backend conversam: cada rota, o que recebe e o que devolve. A IA não cria rotas que não estejam aqui sem propor antes.

## 1. Formato padrão de resposta
Sucesso:
```json
{ "data": { }, "error": null }
```
Erro:
```json
{ "data": null, "error": { "code": "NOT_FOUND", "message": "Recurso não encontrado" } }
```
- **Códigos de erro usados:** [PREENCHER — ex.: VALIDATION_ERROR, UNAUTHORIZED, FORBIDDEN, NOT_FOUND, CONFLICT, RATE_LIMITED]
- **Paginação:** [PREENCHER — ex.: `?page=1&limit=20`, resposta com `total`]
- **Versionamento:** [PREENCHER — ex.: prefixo `/api/v1`]

## 2. Rotas
### [GET /api/recurso]
- **Login:** [sim/não] · **Quem pode:** [papel]
- **Recebe:** [parâmetros]
- **Devolve:** [exemplo de resposta]
- **Erros:** [códigos possíveis]

### [POST /api/recurso]
- **Login:** [sim/não] · **Quem pode:** [papel]
- **Recebe:** `{ "[campo]": "[exemplo]" }`
- **Valida:** [regras]
- **Devolve:** [exemplo de resposta]
- **Erros:** [códigos possíveis]

> Repita o bloco para cada rota. Rota nova só entra com o bloco completo.

## 3. Regras gerais
- Toda rota privada valida autenticação e permissão no servidor (ver SECURITY.md)
- Toda entrada é validada no servidor antes de qualquer uso
- [PREENCHER — limites de requisições, tamanho máximo de payload, uploads]

---

## Regras para o agente de IA
1. Não crie, renomeie nem mude o contrato de uma rota sem atualizar este documento na mesma mudança.
2. Respostas seguem sempre o formato da seção 1 — sem exceções por rota.
3. Erros nunca expõem detalhes internos (SQL, stack trace); mensagem genérica + código.
4. Rota nova precisa de teste de integração (ver TESTING.md), incluindo o caso sem permissão.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um especialista em design de APIs. A partir do PRD.md e do DATABASE.md já preenchidos, preencha o API.md abaixo com todas as rotas necessárias para a versão 1 — nem uma a mais.

Produto: [COLE AQUI O PRD E O DATABASE PREENCHIDOS]

Defina: formato único de sucesso/erro, códigos de erro, paginação e, para cada rota, método, caminho, login, papel autorizado, parâmetros, validações, exemplo de resposta e erros possíveis. Use nomes de recursos consistentes com as tabelas do DATABASE.md.
```
