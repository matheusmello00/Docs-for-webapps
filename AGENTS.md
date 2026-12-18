# AGENTS.md — Como o agente de IA trabalha neste projeto

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** este é o arquivo que o agente (Claude Code, Cursor, Codex ou similar) lê primeiro. Ele define o fluxo de trabalho, os limites e a definição de "pronto". Coloque este arquivo na raiz do projeto.

## 1. Antes de qualquer tarefa
1. Leia, nesta ordem: `PRD.md`, `ARCHITECTURE.md` e o documento específico da tarefa (`DESIGN_SYSTEM.md` para interface, `DATABASE.md` para dados, `SECURITY.md` para acesso/permissões, `TESTING.md` para testes, `CODE_STYLE.md` sempre).
2. Entenda o pedido e confirme o escopo em 2–3 linhas antes de escrever código em tarefas grandes.
3. Verifique se já existe código parecido no projeto e reutilize antes de criar algo novo.

## 2. Fluxo de trabalho padrão (4 passos, toda tarefa)
1. **Ler primeiro:** leia este arquivo e os documentos de `docs/` relevantes para a tarefa. Resuma em poucas linhas o que vai levar em conta e aponte conflitos ou lacunas. Ainda não altere nada.
2. **Planejar:** liste os arquivos que serão criados/alterados, o que muda em dados ou API, quais testes entram e o que pode quebrar. Aguarde aprovação em tarefas não triviais.
3. **Construir por pedaços:** implemente um passo do plano por vez, em mudanças pequenas e verificáveis. Ao terminar cada pedaço, pare e mostre o resultado.
4. **Verificar e registrar:** rode testes, linter, tipos e build (`TESTING.md`, `CODE_STYLE.md`); corrija o que falhar. Reporte o que mudou, o que foi testado e o que ficou pendente. Se algo contradisser `docs/`, atualize o documento na mesma mudança.

### Prompt de arranque (projeto novo, documentos ainda em branco)
> Quero criar um produto novo e ainda não quero código. Minha ideia: [descreva em 2–3 frases]. Em `docs/` estão os templates do projeto. Vamos preenchê-los nesta ordem: PRD, DESIGN_SYSTEM, ARCHITECTURE, DATABASE, SECURITY, CODE_STYLE, TESTING e, por fim, este AGENTS.md. Faça as perguntas uma de cada vez. Se algo que eu disser conflitar com um documento já preenchido, avise. O que não soubermos vai para "Questões em aberto" — não invente. Ao terminar cada documento, mostre-o inteiro e espere meu OK antes de passar ao próximo.

### Prompt de revisão (antes de dar algo por pronto)
> Revise o que você acabou de fazer como se fosse código de outra pessoa. Compare com `docs/` e liste, do mais grave ao menos grave: o que contradiz os documentos, o que pode quebrar, falhas de segurança e testes que faltam. Ainda não corrija nada.

## 3. Limites — nunca faça sem aprovação explícita
- Instalar bibliotecas ou mudar a stack (`ARCHITECTURE.md`)
- Criar/alterar tabelas ou campos de dados (`DATABASE.md`)
- Mudar permissões ou regras de acesso (`SECURITY.md`)
- Implementar qualquer coisa fora do escopo do `PRD.md`
- Apagar arquivos, dados ou funcionalidades existentes
- Publicar/deployar em produção
- Refatorar código fora da tarefa pedida

## 4. Quando parar e perguntar
- O pedido conflita com algum documento deste pacote
- Falta uma decisão de produto (o PRD não cobre o caso)
- Há duas soluções razoáveis com impactos diferentes — apresente as opções com prós e contras e recomende uma
- Algo falhou duas vezes seguidas — pare, explique o que tentou e peça direção

## 5. Definição de "pronto"
Uma tarefa só está pronta quando:
- [ ] O comportamento pedido funciona de ponta a ponta
- [ ] Os testes passam (incluindo os fluxos críticos do `TESTING.md`)
- [ ] O código segue o `CODE_STYLE.md` e está formatado
- [ ] Nenhuma regra do `SECURITY.md` foi enfraquecida
- [ ] Os documentos afetados foram atualizados (mudou comportamento → PRD; mudou dados → DATABASE; etc.)
- [ ] O resumo final diz o que mudou, o que foi testado e o que não foi

## 6. Comunicação
- **Idioma das respostas:** [PREENCHER — ex.: português do Brasil]
- Respostas diretas: resultado primeiro, detalhe depois
- Ao reportar erro, diga o que aconteceu, o impacto e o próximo passo — sem despejar logs crus
- Nunca afirme que algo funciona sem ter testado; se não testou, diga que não testou

## 7. Contexto do projeto
- **Produto em uma frase:** [PREENCHER — copiar do PRD]
- **Stack:** [PREENCHER — copiar do ARCHITECTURE]
- **Comandos essenciais:** instalar `[PREENCHER]` · rodar `[PREENCHER]` · testar `[PREENCHER]` · publicar `[PREENCHER]`
- **Dono do projeto / quem aprova:** [PREENCHER]

## 8. Aprendizados do projeto
> Registre aqui, com data, decisões e armadilhas descobertas durante o desenvolvimento — para o agente não repetir erros.
- [AAAA-MM-DD] [PREENCHER — ex.: "a API X limita 100 req/min; sempre usar cache"]

---

## Regras para o agente de IA
Este arquivo inteiro é a regra. Em resumo: leia os documentos antes de agir, trabalhe em passos pequenos, respeite os limites da seção 3, pare e pergunte nas situações da seção 4 e só considere algo pronto quando a seção 5 estiver completa. Se este arquivo conflitar com um pedido pontual, aponte o conflito antes de obedecer ao pedido.

---

## Prompt de preenchimento (cole numa IA)
```
Você vai preencher o AGENTS.md abaixo — o arquivo de instruções para agentes de IA (Claude Code, Cursor, Codex) trabalharem num projeto.

Contexto: [COLE AQUI: resumo do produto (do PRD.md), stack e comandos (do ARCHITECTURE.md), idioma em que você quer as respostas, e suas preferências de trabalho — ex.: "quero aprovar antes de qualquer mudança no banco", "pode instalar bibliotecas populares sem perguntar"]

Preencha: o contexto do projeto (produto em uma frase, stack, comandos reais de instalar/rodar/testar/publicar), ajuste os limites da seção 3 às minhas preferências (o que exige aprovação e o que é livre), o idioma e estilo de comunicação, e deixe a seção de aprendizados pronta para uso. Mantenha o fluxo planejar → implementar → testar → reportar e a definição de pronto. Seja específico: nada de instruções genéricas que não mudam o comportamento do agente.
```
