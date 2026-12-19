# opencode-action

Action interna que responde a comentários `/oc` e `/opencode` em issues e pull requests usando o **OpenCode v2** (`opencode run --standalone`). A resposta é publicada como comentário.

Ela substitui a `anomalyco/opencode/github`, que deixou de ser publicada na v2. O CLI da v2 não tem mais o subcomando `github` (veja anomalyco/opencode#71789).

## Uso

```yaml
on:
  # Só issue_comment roda o workflow da branch padrão. pull_request_review_comment
  # usa o merge commit do PR, então o PR poderia alterar o próprio workflow.
  issue_comment:
    types: [created]

jobs:
  opencode:
    if: startsWith(github.event.comment.body, '/oc')
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      issues: write
    steps:
      - uses: actions/checkout@v4
      - uses: org-nexus-projects/opencode-action@v1
        with:
          model: opencode-go/kimi-k3.1-pro
          opencode_api_key: ${{ secrets.OPENCODE_API_KEY }}
```

## Inputs

| Input | Padrão | Descrição |
|---|---|---|
| `model` | — | `provider/model` ou `provider/model#variant` |
| `opencode_api_key` | — | Chave do OpenCode Zen/Go, exposta ao CLI como `OPENCODE_API_KEY` |
| `prompt` | genérico | Instruções do repo, enviadas antes do contexto do GitHub e do pedido |
| `mentions` | `/oc,/opencode` | Prefixos que disparam a action, comparados sem diferenciar maiúsculas, no início do comentário |
| `config` | `config/read-only.json` | Caminho, relativo ao workspace, de uma config v2 em **JSON** |
| `agent` | padrão do OpenCode | Agent primário |
| `version` | `latest` | Versão ou dist-tag do CLI no npm |
| `allow_forks` | `false` | Responder também em PRs de fork |
| `allowed_associations` | `OWNER,MEMBER,COLLABORATOR` | Quem pode disparar |
| `github_token` | `github.token` | Token usado para reagir, ler o PR e comentar |

## O que acontece

1. A action ignora eventos que não são comentário, comentários sem o prefixo, autores fora de `allowed_associations` e PRs de fork (a menos que `allow_forks` esteja ligado).
2. Reage com 👀 e baixa `@opencode/cli-linux-<arch>` do npm, conferindo o tarball contra o `dist.integrity` do registro. Copia a config para `/etc/opencode/opencode.json`. A config de sistema tem a maior precedência da v2, então nenhuma config de projeto consegue afrouxar as permissões.
3. Em issues, roda no checkout da branch padrão. Em PRs, roda num snapshot sanitizado do head, sem histórico e sem `AGENTS.md`, `CLAUDE.md`, `.agents/`, `.claude/`, `.opencode/`, `opencode.json(c)` e symlinks. Assim o código revisado não muda as instruções do revisor. As instruções e skills confiáveis devem ser instaladas pelo workflow em `~/.config/opencode/` e `~/.claude/skills/` a partir da branch padrão.
4. Roda `opencode run --standalone --archived --format json` e publica o texto da última mensagem do assistente. Em review comments, responde na própria thread.
5. Reage com 🚀 quando dá certo. Quando falha, comenta o erro com o link da execução e reage com 😕.

Em modo não interativo, o OpenCode rejeita sozinho qualquer permissão que caia em `ask`. Por isso a execução não trava esperando aprovação.

## Config

O formato é o da v2: um array `permissions` com `action`/`resource`/`effect`, em que vale a última regra que bater, e `shell` no lugar de `bash`. A chave v1 `permission` ainda funciona, mas está deprecated, e a action emite um aviso quando a encontra. A config padrão (`config/read-only.json`) só permite leitura (exceto `.env*` e `/proc`), `glob`/`grep`, skills, o subagent `explore`, `gh pr diff/view`, `gh issue view`, `git status`, `ls` e `wc`. Fora do projeto, só lê `~/.claude/skills`, `~/.config/opencode` e `~/work` (onde fica o checkout da branch padrão).

## Versionamento

Os consumidores usam a tag móvel `v1`. Para publicar uma mudança compatível:

```bash
git tag -f v1 && git push -f origin v1
```
