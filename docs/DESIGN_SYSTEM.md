# DESIGN_SYSTEM.md — Sistema de Design

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** definir a identidade visual e os componentes da interface para que todas as telas pareçam parte do mesmo produto. Nenhuma cor, fonte ou espaçamento fora deste documento deve aparecer na interface.

## 1. Princípios de design
- [PREENCHER — ex.: "Clareza acima de decoração: o usuário decide em segundos"]
- [PREENCHER]
- [PREENCHER]

## 2. Cores
| Token | Valor (hex) | Uso |
|---|---|---|
| `--color-primary` | [PREENCHER] | Botões principais, links, destaques |
| `--color-primary-hover` | [PREENCHER] | Hover do primário |
| `--color-background` | [PREENCHER] | Fundo geral |
| `--color-surface` | [PREENCHER] | Cards, painéis |
| `--color-text` | [PREENCHER] | Texto principal |
| `--color-text-muted` | [PREENCHER] | Texto secundário |
| `--color-border` | [PREENCHER] | Bordas e divisores |
| `--color-success` | [PREENCHER] | Confirmações |
| `--color-warning` | [PREENCHER] | Alertas |
| `--color-error` | [PREENCHER] | Erros e ações destrutivas |

- **Modo escuro:** [PREENCHER — sim/não]. Se sim, preencha a tabela equivalente abaixo (mesmos tokens, valores do tema escuro) e defina o comportamento padrão: [PREENCHER — segue o sistema / claro por padrão / escolha do usuário salva]

| Token | Valor no modo escuro |
|---|---|
| `--color-background` | [PREENCHER] |
| `--color-surface` | [PREENCHER] |
| `--color-text` | [PREENCHER] |
| `--color-text-muted` | [PREENCHER] |
| `--color-border` | [PREENCHER] |

**Nomenclatura de tokens:** cores, espaçamentos, raios e sombras vivem como variáveis nomeadas (CSS custom properties ou equivalente da stack) com os nomes desta tabela. Componentes consomem tokens, nunca valores crus.

## 3. Tipografia
- **Fonte principal:** [PREENCHER — ex.: Inter, system-ui]
- **Fonte de títulos (se diferente):** [PREENCHER]
- **Escala:** H1 [PREENCHER]px · H2 [PREENCHER]px · H3 [PREENCHER]px · corpo [PREENCHER]px · pequeno [PREENCHER]px
- **Pesos usados:** [PREENCHER — ex.: 400, 600, 700]
- **Altura de linha:** [PREENCHER — ex.: 1.5]

## 4. Espaçamento e layout
- **Escala de espaçamento (px):** 4, 8, 12, 16, 24, 32, 48, 64 — usar somente estes valores
- **Largura máxima do conteúdo:** [PREENCHER — ex.: 1200px]
- **Breakpoints:** mobile < [PREENCHER]px · tablet [PREENCHER]px · desktop ≥ [PREENCHER]px
- **Raio de borda:** [PREENCHER — ex.: 8px cards, 6px botões]
- **Sombras:** [PREENCHER — definir 2-3 níveis ou "sem sombras"]

## 5. Componentes
Para cada componente: aparência, estados (padrão, hover, foco, desabilitado, erro) e quando usar.

- **Botão primário:** [PREENCHER]
- **Botão secundário:** [PREENCHER]
- **Botão destrutivo:** [PREENCHER]
- **Campo de texto / formulário:** [PREENCHER]
- **Card:** [PREENCHER]
- **Tabela / lista:** [PREENCHER]
- **Modal / diálogo:** [PREENCHER]
- **Toast / notificação:** [PREENCHER]
- **Navegação (menu, abas):** [PREENCHER]
- **Estados vazios (empty states):** [PREENCHER — o que mostrar quando não há dados]
- **Loading:** [PREENCHER — skeleton, spinner]

## 6. Iconografia e imagens
- **Biblioteca de ícones:** [PREENCHER — ex.: Lucide]
- **Regras:** [PREENCHER — tamanho padrão, quando usar ícone com/sem texto]

## 7. Tom de voz da interface
- **Idioma da UI:** [PREENCHER]
- **Tom:** [PREENCHER — ex.: direto e profissional, sem jargão]
- **Exemplos:** botão de salvar = "[PREENCHER]" · mensagem de erro = "[PREENCHER]"

## 8. Acessibilidade
- Contraste mínimo: [PREENCHER — ex.: WCAG AA, 4.5:1]
- Foco visível em todos os elementos interativos: obrigatório
- Áreas de toque mínimas: [PREENCHER — ex.: 44px]

---

## Regras para o agente de IA
1. Use somente os tokens de cor, fonte e espaçamento definidos aqui. Nunca introduza valores arbitrários (ex.: `#3b82f6` solto, `margin: 13px`).
2. Reutilize os componentes da seção 5 antes de criar novos. Componente novo só com aprovação e registro neste arquivo.
3. Toda tela nova deve ser responsiva nos breakpoints definidos e ter estados de loading, vazio e erro.
4. Nunca use emoji como ícone de interface se houver biblioteca de ícones definida.
5. Textos da interface seguem o tom da seção 7 e o idioma definido.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um designer de produto. Vou descrever um produto e você vai preencher o DESIGN_SYSTEM.md abaixo com um sistema visual completo, coerente e pronto para implementar.

Produto: [COLE AQUI: o que é o produto, público-alvo, referências visuais que você gosta (sites/apps) e a sensação desejada — ex.: "profissional e limpo, como Linear" ou "colorido e amigável"]

Preencha: 3 princípios de design, paleta completa com tokens CSS e hex (primária, fundo, superfície, texto, bordas, sucesso/alerta/erro), tipografia com escala, escala de espaçamento, breakpoints, e a especificação dos componentes (botões, campos, cards, tabelas, modais, toasts, navegação, empty states e loading) incluindo estados. Garanta contraste WCAG AA entre texto e fundo. Não deixe campos vagos: valores concretos em tudo.
```
