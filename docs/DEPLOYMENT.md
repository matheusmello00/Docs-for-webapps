# DEPLOYMENT.md — Como publicar

> Versão do template: 1.1 · Atualizado em: [DATA] · Responsável: [NOME]

> **Função:** os passos para colocar uma versão nova no ar — e para voltar atrás se algo sair mal. Publicar sem este roteiro é apostar.

## 1. Ambientes
| Ambiente | URL | Para quê |
|---|---|---|
| Local | [PREENCHER] | Desenvolvimento |
| Testes/Homologação | [PREENCHER ou "não há"] | Validar antes de produção |
| Produção | [PREENCHER] | Usuários reais |

## 2. Variáveis de ambiente
- Os **valores** ficam em: [PREENCHER — ex.: painel do provedor de hospedagem]
- Os **nomes** ficam em `.env.example` no repositório (sem valores)
- Variáveis obrigatórias: [PREENCHER — lista; deve bater com o ARCHITECTURE.md]

## 3. Publicar (passo a passo)
1. Testes, linter, tipos e build — tudo verde (ver TESTING.md)
2. Migrações de banco aplicadas (ver DATABASE.md)
3. Publicar com: [PREENCHER — comando ou botão exato]
4. Conferir os percursos críticos em produção (ver TESTING.md)
5. Registrar a versão no CHANGELOG.md

## 4. Se algo sair mal
- **Voltar à versão anterior:** [PREENCHER — comando ou botão exato]
- **Migração problemática:** [PREENCHER — como reverter sem perder dados]
- **Quem decide reverter:** [PREENCHER]

## 5. Backup
- **O que é copiado:** [PREENCHER — banco, arquivos]
- **Frequência e retenção:** [PREENCHER]
- **Último teste de restauração:** [PREENCHER — data; backup sem teste de restauração é esperança, não backup]

---

## Regras para o agente de IA
1. Nunca publique em produção sem aprovação explícita do responsável.
2. Antes de publicar, confirme cada item do passo 3 e reporte o resultado de cada um.
3. Migração destrutiva (apagar coluna/tabela com dados) exige aprovação separada e backup confirmado.
4. Depois de publicar, verifique os percursos críticos e reporte o estado real — não presuma sucesso.

---

## Prompt de preenchimento (cole numa IA)
```
Você é um especialista em DevOps pragmático. A partir do ARCHITECTURE.md já preenchido, preencha o DEPLOYMENT.md abaixo com o roteiro de publicação mais simples e seguro para esta stack: ambientes, onde ficam os valores das variáveis, passos exatos de publicação, como reverter uma versão e uma migração, e a política de backup com teste de restauração.

Produto: [COLE AQUI O ARCHITECTURE PREENCHIDO]

Seja específico: comandos e botões reais da stack escolhida, nada de "faça o deploy".
```
