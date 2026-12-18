<div align="center">

[English](README.md) · **🌐 Português** · [Español](README.es.md)

<img src="assets/banner.svg" alt="Documentação para Estruturação de Projetos em Vibe Coding — Matheus Mello" width="100%">

*Oito documentos para escrever antes de pedir uma única linha de código à IA, para o seu agente construir o que você decidiu em vez de inventar o que ele adivinhou: produto, design, arquitetura, dados, segurança, estilo de código, testes e como a IA trabalha com você.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Say%20hello-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
<a href="https://wa.me/351920102358"><img src="https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/docs-for-webapps?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Comece antes da primeira linha de código

Quando a IA "inventa" coisas ao programar, geralmente é porque ninguém disse a ela o que construir. Um prompt mais longo não resolve: o prompt some na sessão seguinte. O que resolve é deixar por escrito, em arquivos que o agente lê antes de tocar em qualquer coisa, tudo o que ele não deveria adivinhar.

| # | Documento | Define | Preencha quando |
|---|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Produto: o que você constrói, para quem, e o que fica de fora | Primeiro, sempre |
| 2 | [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) | Design: cores, fontes, espaçamentos e componentes | Logo após o PRD |
| 3 | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Arquitetura: com o que é feito e onde fica cada coisa | Com o PRD em mãos |
| 4 | [`docs/DATABASE.md`](docs/DATABASE.md) | Dados: o que se guarda e como se relaciona | Antes de qualquer tela que salva dados |
| 5 | [`docs/SECURITY.md`](docs/SECURITY.md) | Segurança: quem entra e o que cada papel pode tocar | Desde o primeiro dia |
| 6 | [`docs/CODE_STYLE.md`](docs/CODE_STYLE.md) | Estilo de código: tudo parecendo escrito pela mesma pessoa | Com a stack escolhida |
| 7 | [`docs/TESTING.md`](docs/TESTING.md) | Testes: o que nunca pode falhar | Derivado das jornadas do PRD |
| 8 | [`AGENTS.md`](AGENTS.md) | Como o agente de IA trabalha com você | Por último: ele resume o pacote |

> **Quando o projeto crescer**, adicione os seis extras em `docs/`: `UX_FLOWS.md` (percursos do usuário), `API.md` (rotas), `DECISIONS.md` (o que já foi decidido), `ROADMAP.md` (o que vai antes), `DEPLOYMENT.md` (como publicar e voltar atrás) e `CHANGELOG.md` (o que mudou em cada versão).

Cada template é genérico, em português do Brasil, com campos `[PREENCHER]`, regras claras para o agente e um **prompt de preenchimento** no final do arquivo, pronto para colar numa IA e gerar o documento a partir de uma descrição curta do seu projeto. Os nomes dos arquivos ficam em inglês para qualquer ferramenta reconhecer; o conteúdo, escreva no seu idioma.

## 🧱 Como o pacote é montado

```
seu-projeto/
├── AGENTS.md        # Lido primeiro por Codex, Cursor e a maioria dos agentes
├── CLAUDE.md        # Entrada do Claude Code: aponta para o AGENTS.md
├── docs/
│   ├── PRD.md
│   ├── DESIGN_SYSTEM.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── SECURITY.md
│   ├── CODE_STYLE.md
│   ├── TESTING.md
│   ├── UX_FLOWS.md      # extra: percursos do usuário
│   ├── API.md           # extra: contrato da API
│   ├── DECISIONS.md     # extra: registro de decisões
│   ├── ROADMAP.md       # extra: o que vai antes
│   ├── DEPLOYMENT.md    # extra: publicação e rollback
│   └── CHANGELOG.md     # extra: mudanças por versão
└── src/
```

Cada documento abre com sua regra de guarda ("o que não está aqui não se constrói sem perguntar"), define seus campos e fecha com as regras que o agente deve seguir e o seu prompt de preenchimento. O `AGENTS.md` traz o método de trabalho: um prompt de arranque que preenche todos os documentos pergunta a pergunta, um ciclo de 4 passos para cada tarefa (ler → planejar → construir por pedaços → verificar e registrar) e um prompt de revisão para rodar antes de dar algo por pronto.

## 🔌 Funciona com

Claude Code, Cursor, Codex e qualquer agente que leia `AGENTS.md` ou `CLAUDE.md` na raiz do projeto. Em construtores no navegador, como o Lovable, os documentos funcionam como a especificação que você cola nos prompts; o fluxo completo do agente vale nas ferramentas de código. Não precisa de chave de API nem serviço externo: o pacote é Markdown puro.

## 📦 Como usar

### Copie para um projeto novo

```bash
git clone https://github.com/matheusmello00/docs-for-webapps.git
cp -R docs-for-webapps/AGENTS.md docs-for-webapps/CLAUDE.md docs-for-webapps/docs seu-projeto/
```

### Preencha os documentos com a sua IA

Cole o prompt de arranque do `AGENTS.md` no seu agente, descreva sua ideia em duas ou três frases e responda uma pergunta de cada vez. Revise cada documento antes de passar ao próximo. Só peça código quando os oito estiverem revisados.

### Depois, trabalhe no ciclo de 4 passos

1. **Ler primeiro** — o agente lê o `AGENTS.md` e os documentos relevantes e aponta conflitos.
2. **Planejar** — arquivos tocados, mudanças em dados/API, testes que entram, o que pode quebrar. Você aprova.
3. **Construir por pedaços** — um passo de cada vez, mostrado a você antes do próximo.
4. **Verificar e registrar** — testes, linter, tipos e build verdes; documentos atualizados na mesma mudança.

## 🚀 Eu montei meus web apps com esse modelo

Utilizei esse modelo de documentação para estruturar meus próprios web apps — ferramentas de produto como **Smart Prioritizer**, **Product Builder Canvas**, **Planner Docs** e **Agent.MD**, publicados no meu portfólio em [matheusmello.lovable.app](https://matheusmello.lovable.app). Escrever os oito documentos antes foi o que manteve cada app coerente da primeira à última tela: o agente parou de adivinhar o produto, o modelo de dados e a identidade visual, porque tudo já estava decidido em arquivos que ele lê antes de programar.

## 🙏 Créditos

O framework dos 8 documentos foi popularizado por [Diego García (@diegoeldemarketing)](https://www.instagram.com/diegoeldemarketing/) no conteúdo dele sobre vibe coding. Este repositório é a minha edição expandida, em português do Brasil, desse framework: templates reescritos, prompts de preenchimento dentro de cada arquivo e guardas extras (campos derivados, testes de isolamento entre usuários, RGPD, tokens de design e modo escuro, convenções de git e registro de decisões).

## 📄 Licença

MIT — copie, adapte, use nos seus projetos. Veja [LICENSE](LICENSE).

## 👤 Autor

Feito por [Matheus Mello](https://github.com/matheusmello00)
