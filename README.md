# opencode-action

Action interna que responde a comentários `/oc` e `/opencode` em issues e pull requests usando o **OpenCode v2** (`opencode run --standalone`). A resposta é publicada como comentário.

Ela substitui a `anomalyco/opencode/github`, que deixou de ser publicada na v2. O CLI da v2 não tem mais o subcomando `github` (veja anomalyco/opencode#71789).

## Uso

```yaml
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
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
| `version` | `latest` | Versão do CLI |
| `allowed_associations` | `OWNER,MEMBER,COLLABORATOR` | Quem pode disparar |
| `github_token` | `github.token` | Token usado para reagir, ler o PR e comentar |

## O que acontece

1. A action ignora eventos que não são comentário, comentários sem o prefixo e autores fora de `allowed_associations`.
2. Reage com 👀, instala o CLI e copia a config para `/etc/opencode/opencode.json`. A config de sistema tem a maior precedência da v2, então uma `opencode.json` incluída no PR não consegue afrouxar as permissões.
3. Em PRs, faz checkout do head e busca a branch base, para que `git diff origin/<base>...HEAD` funcione.
4. Roda `opencode run --standalone --archived --format json` e publica o texto da última mensagem do assistente. Em review comments, responde na própria thread.
5. Reage com 🚀 quando dá certo. Quando falha, comenta o erro com o link da execução e reage com 😕.

Em modo não interativo, o OpenCode rejeita sozinho qualquer permissão que caia em `ask`. Por isso a execução não trava esperando aprovação.

## Config

O formato é o da v2: um array `permissions` com `action`/`resource`/`effect`, em que vale a última regra que bater, e `shell` no lugar de `bash`. A chave v1 `permission` ainda funciona, mas está deprecated, e a action emite um aviso quando a encontra. A config padrão (`config/read-only.json`) só permite leitura, `glob`/`grep`, skills, o subagent `explore` e comandos de leitura do `git` e do `gh`.

## Versionamento

Os consumidores usam a tag móvel `v1`. Para publicar uma mudança compatível:

```bash
git tag -f v1 && git push -f origin v1
```
