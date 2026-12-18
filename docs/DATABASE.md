# DATABASE.md — Modelo de Dados

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** definir quais dados o sistema guarda, como se relacionam e quais regras eles obedecem. Nenhuma tabela, campo ou relação nova entra sem estar aqui.

## 1. Banco de dados
- **Tecnologia:** [PREENCHER — ex.: PostgreSQL, SQLite, Supabase]
- **Onde fica:** [PREENCHER]
- **Convenções:** [PREENCHER — ex.: tabelas no plural em snake_case, ids UUID, toda tabela tem created_at/updated_at]

## 2. Entidades
### 2.1 [NOME_DA_ENTIDADE]
**Para que serve:** [PREENCHER]
| Campo | Tipo | Obrigatório | Regras / observações |
|---|---|---|---|
| id | [PREENCHER] | sim | chave primária |
| [PREENCHER] | [PREENCHER] | sim/não | [PREENCHER — unicidade, formato, valores permitidos] |
| created_at | timestamp | sim | preenchido automaticamente |
| updated_at | timestamp | sim | atualizado a cada edição |

### 2.2 [NOME_DA_ENTIDADE]
**Para que serve:** [PREENCHER]
| Campo | Tipo | Obrigatório | Regras / observações |
|---|---|---|---|
| id | [PREENCHER] | sim | chave primária |
| [PREENCHER] | [PREENCHER] | sim/não | [PREENCHER] |

> Repita a subseção para cada entidade. Se o produto não tiver banco de dados, escreva isso aqui e explique onde os dados vivem (ex.: localStorage, arquivos).

## 3. Relações
- **[Entidade A] 1 → N [Entidade B]:** [PREENCHER — ex.: "um usuário tem muitas iniciativas; apagar o usuário apaga as iniciativas (cascade)"]
- **[Entidade B] N → N [Entidade C]:** [PREENCHER — tabela de junção, se houver]

## 4. Regras de integridade
- [PREENCHER — ex.: "score calculado nunca é digitado pelo usuário; é derivado dos campos X, Y, Z"]
- [PREENCHER — ex.: "email único por usuário"]
- [PREENCHER — o que acontece ao excluir registros relacionados]

### 4.1 Campos derivados (calculados)
- Valores calculados (scores, totais, rankings, status derivados) **nunca são a fonte da verdade**: são sempre recalculados a partir dos campos de entrada.
- Se um valor derivado for guardado por performance (cache), registre aqui: qual campo, de quais entradas deriva, e quando é recalculado (ex.: a cada edição das entradas).
- O usuário nunca digita um campo derivado; a interface só exibe o resultado do cálculo.
- [PREENCHER — liste os campos derivados do produto e suas fórmulas, ou "nenhum"]

## 5. Dados sensíveis
| Dado | Sensibilidade | Como é protegido |
|---|---|---|
| [PREENCHER — ex.: senhas] | alta | [PREENCHER — ex.: hash bcrypt, nunca texto puro] |
| [PREENCHER] | [PREENCHER] | [PREENCHER] |

## 6. Consultas e índices importantes
- [PREENCHER — consultas frequentes e índices criados para elas]

## 7. Migrações e evolução
- **Como o schema muda:** [PREENCHER — ex.: arquivos de migração numerados, nunca alteração manual em produção]
- **Dados iniciais (seed):** [PREENCHER]

## 8. Retenção e exclusão
- [PREENCHER — por quanto tempo os dados ficam, como o usuário exclui a conta/dados, backups]

---

## Regras para o agente de IA
1. Nunca crie, altere ou apague tabelas/campos sem atualizar este documento na mesma mudança.
2. Respeite tipos, obrigatoriedade e regras de integridade exatamente como definidos. Valide no servidor, não só na interface.
3. Campos derivados (cálculos) são calculados pelo sistema, nunca aceitos como entrada do usuário.
4. Nunca guarde senhas ou segredos em texto puro; siga a seção 5.
5. Mudanças de schema passam pelo processo da seção 7 — nada de SQL solto em produção.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um especialista em modelagem de dados. Vou descrever um produto e você vai preencher o DATABASE.md abaixo com o modelo de dados completo do MVP.

Produto: [COLE AQUI: descrição do produto e das funcionalidades do MVP — idealmente cole o PRD.md já preenchido. Informe também se haverá login de usuários e quais informações cada tela precisa mostrar/guardar]

Preencha: tecnologia recomendada e convenções, todas as entidades com campos (tipo, obrigatoriedade e regras), relações entre entidades incluindo comportamento ao excluir, regras de integridade, dados sensíveis e como protegê-los, índices para as consultas mais frequentes, processo de migrações e política de retenção/exclusão. Marque com [A CONFIRMAR] qualquer campo cuja necessidade não esteja clara na descrição.
```
