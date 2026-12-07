# .github da Monaco

Padrões que valem para **todos os repositórios** da organização `monaco-gg`: o template de PR, o guia de contribuição e a política de segurança. Quando um repositório não tem o próprio arquivo, o GitHub usa o daqui.

| Arquivo | O que é |
|---|---|
| `.github/pull_request_template.md` | Template de todo PR: O quê, Por quê, Como testei, Risco e rollback, e o checklist |
| `CONTRIBUTING.md` | Fluxo de trabalho: branch, PR, commits, merge e publicação |
| `SECURITY.md` | Como reportar uma vulnerabilidade |
| `docs/README-modelo.md` | Modelo de README que todo repositório segue |
| `.github/workflows/pr-padrao.yml` | Check `PR padrão`: título em Conventional Commits e as 4 seções da descrição. Obrigatório em todos os repositórios pelo ruleset da organização |
| `.github/workflows/box-testes.yml` | `Box - Testes` deste repositório: actionlint em todos os workflows daqui (um erro no `PR padrão` ou no `versao.yml` trava a organização inteira) |

## Por que este repositório é público

O GitHub **só** aplica os arquivos padrão (template de PR, CONTRIBUTING, SECURITY) a partir de um repositório `.github` **público**; repositório privado não funciona, nem para aplicar aos nossos repositórios privados. Por isso este é o único repositório público ativo da organização. A regra `block-public-repos` continua barrando repositório novo público: este foi criado com a regra desligada por um instante, e ela não muda a visibilidade de quem já existe.

**O que pode entrar aqui:** só padrões genéricos de trabalho.
**O que nunca entra:** nome de cliente, número, projeto ou URL internos, nome de segredo, dado de usuário ou qualquer coisa que não possa estar na internet. Na dúvida, o conteúdo vai para um repositório privado (por exemplo, `infrastructure`) e este aqui só aponta para lá.

## Não arquive nem apague

Os arquivos daqui não são copiados para os outros repositórios: o GitHub lê direto deste repositório a cada PR. Se ele for apagado, ou tornado privado, todos os repositórios perdem o template de PR e o guia de contribuição, e o check obrigatório `PR padrão` deixa de rodar, o que trava o merge em todos eles. Pelo mesmo motivo, `.github/workflows/pr-padrao.yml` não muda de nome nem de lugar sem antes ajustar o ruleset.

## Como mudar um padrão

Por PR neste repositório, como em qualquer outro. A mudança vale para todos os repositórios assim que for mesclada.
