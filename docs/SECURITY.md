# SECURITY.md — Segurança e Permissões

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** definir quem pode entrar no sistema, o que cada perfil pode fazer e como os dados são protegidos. Segurança não é um recurso a adicionar depois: toda funcionalidade nova nasce obedecendo a este documento.

## 1. Autenticação
- **Método:** [PREENCHER — ex.: email+senha, magic link, login social, sem login]
- **Provedor:** [PREENCHER — ex.: Supabase Auth, Clerk, próprio]
- **Sessão:** [PREENCHER — duração, expiração, logout]
- **Recuperação de acesso:** [PREENCHER]
- **Requisitos de senha (se houver):** [PREENCHER]

## 2. Perfis e permissões
| Ação / recurso | Visitante | Usuário | Admin |
|---|---|---|---|
| [PREENCHER — ex.: ver conteúdo público] | sim/não | sim/não | sim/não |
| [PREENCHER — ex.: criar/editar os próprios dados] | sim/não | sim/não | sim/não |
| [PREENCHER — ex.: ver dados de outros usuários] | sim/não | sim/não | sim/não |
| [PREENCHER — ex.: excluir registros] | sim/não | sim/não | sim/não |
| [PREENCHER — ex.: gerenciar usuários] | sim/não | sim/não | sim/não |

**Regra de ouro:** [PREENCHER — ex.: "um usuário só acessa os próprios dados; toda consulta filtra pelo dono"]

## 3. Proteção de dados
- **Em trânsito:** HTTPS obrigatório em tudo
- **Em repouso:** [PREENCHER — criptografia do provedor, hashes]
- **Segredos e chaves:** somente em variáveis de ambiente; nunca no código, no repositório ou no frontend
- **Dados pessoais coletados:** [PREENCHER — lista mínima necessária e finalidade de cada um]

### 3.1 Privacidade e RGPD/GDPR (se houver usuários na UE/EEE ou no Brasil — LGPD)
- **Base legal de cada dado:** [PREENCHER — ex.: execução do contrato, consentimento, interesse legítimo]
- **Consentimento:** [PREENCHER — onde e como é pedido (ex.: cookies, marketing); nunca pré-marcado]
- **Direitos do usuário:** o produto permite [PREENCHER — exportar os próprios dados, corrigir, excluir a conta e os dados]; prazo de resposta: [PREENCHER]
- **Subprocessadores:** [PREENCHER — serviços que tratam dados por você: hospedagem, email, analytics, pagamentos; cada um com DPA/termos aceitos]
- **Retenção:** [PREENCHER — por quanto tempo cada tipo de dado fica guardado e o que dispara a exclusão]
- **Pagamentos:** dados de cartão nunca passam pelo seu servidor nem são guardados — use o checkout do provedor ([PREENCHER — ex.: Stripe, Paddle])

## 4. Validação e abusos
- Toda entrada do usuário é validada no servidor (tipo, tamanho, formato) — validação só no frontend não conta
- [PREENCHER — limites: tamanho de upload, tipos de arquivo aceitos, rate limiting]
- [PREENCHER — proteção contra spam/abuso em formulários públicos]

## 5. Ações destrutivas e sensíveis
- Exclusões exigem confirmação explícita do usuário
- [PREENCHER — quais ações geram registro de auditoria (quem fez, quando)]
- [PREENCHER — soft delete vs. exclusão definitiva]

## 6. Dependências e atualizações
- [PREENCHER — como e com que frequência as dependências são atualizadas/verificadas]

## 7. O que NUNCA fazer
- Nunca expor chaves de API, senhas ou tokens no código ou em logs
- Nunca confiar em dados vindos do cliente sem validação no servidor
- Nunca mostrar mensagens de erro com detalhes internos (stack trace, SQL) ao usuário
- [PREENCHER — proibições específicas do projeto]

## 8. Resposta a incidentes
- **Se uma chave vazar:** [PREENCHER — rotacionar imediatamente e onde]
- **Responsável:** [PREENCHER]

---

## Regras para o agente de IA
1. Antes de implementar qualquer tela, endpoint ou consulta, verifique a tabela de permissões da seção 2. Sem permissão explícita, não implemente.
2. Toda consulta a dados de usuário deve filtrar pelo dono — nunca retorne dados de outro usuário por esquecimento de filtro.
3. Valide toda entrada no servidor. Sanitize qualquer conteúdo que será exibido a outros usuários.
4. Nunca escreva segredos no código, em comentários ou em mensagens de commit. Se encontrar um segredo exposto, pare e avise.
5. Mensagens de erro para o usuário são genéricas; detalhes técnicos vão só para logs internos.
6. Se um pedido enfraquecer alguma regra deste documento, aponte o risco e peça confirmação explícita.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um especialista em segurança de aplicações web. Vou descrever um produto e você vai preencher o SECURITY.md abaixo com regras práticas e proporcionais ao tamanho do projeto — proteção real sem burocracia desnecessária.

Produto: [COLE AQUI: descrição do produto, se haverá login e quais tipos de usuário, quais dados pessoais serão guardados, se haverá pagamentos, uploads ou conteúdo público — idealmente cole o PRD.md e o DATABASE.md já preenchidos]

Preencha: método e provedor de autenticação recomendados, tabela de permissões completa por perfil, regra de isolamento de dados entre usuários, proteção de dados em trânsito e em repouso, validação e limites anti-abuso, tratamento de ações destrutivas, lista do que nunca fazer e plano de resposta a vazamento de chaves. Seja concreto: cada regra deve ser verificável no código.
```
