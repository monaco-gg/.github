# Como contribuir nos repositórios da Monaco

Vale para todos os repositórios da organização, a menos que o próprio repositório tenha um `CONTRIBUTING.md`.

## Fluxo

1. **Branch a partir da principal**, com o nome `tipo/assunto-curto`: `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/`, `perf/`, `ci/`.
2. **Um PR por assunto.** PR pequeno é revisado rápido; se passou de ~400 linhas, veja se dá para dividir.
3. **Título do PR em Conventional Commits:** `tipo(escopo): descrição no imperativo`. Ex.: `fix(login): reenvia o link quando o SMS falha`. O título vira a mensagem do commit (merge por squash) **e a versão** (ver [Versão e publicação](#versão-e-publicação)). Tipos: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `ci`, `build`, `style`, `revert`; o escopo é opcional.
4. **Descrição pelo template:** O quê, Por quê, Como testei, Risco e rollback, cada uma com conteúdo. Trabalhamos assíncronos: quem revisa precisa entender o PR sem reunião. Pela linha de comando, `gh pr create --body-file` (nunca `--fill`).

   **Os itens 3 e 4 são obrigatórios:** o check `PR padrão` roda em todo PR e barra o merge se o título ou a descrição estiverem fora do padrão. Para corrigir, edite o título ou a descrição e clique em **Re-run jobs** no check (editar não roda o check sozinho; fechar e reabrir o PR também funciona). PRs de bots (Dependabot) só precisam do título.
5. **CI verde antes do merge.** Todo repositório tem o workflow `Box - Testes`, e o job `Testes` dele (que junta os outros) é check obrigatório: teste vermelho barra o merge, inclusive no PR do Dependabot. Roda em todo PR e todo push na branch principal, sem filtro de pasta. Não existe quarentena: teste quebrado se conserta ou se remove no mesmo PR.
6. **Merge por squash**, e a branch é apagada sozinha depois do merge.
7. **O merge não publica.** Ele gera a versão e o pacote; produção é uma decisão, pelo botão **Largada - Produção**, com aprovação do dono (ver abaixo).

## Regras da casa

- Nada de push direto na branch principal.
- Segredos nunca no código, no chat ou em arquivo: só no Secret Manager.
- Dado de usuário sempre mascarado fora do sistema (ex.: `55219****6283`).
- Mudança de um cliente vai atrás de feature flag por cliente.
- Ação destrutiva ou de permissão (apagar, IAM, firewall, DNS) só com confirmação explícita de um dono.

## Commits

Conventional Commits também nos commits: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `ci`, `build`. Commit feito com o Claude leva o `Co-Authored-By` dele.

## Versão e publicação

O carro é preparado no **box** e vai para a pista na **largada**. Os workflows têm o mesmo nome em todos os repositórios:

| Workflow | Quando | O que faz |
|---|---|---|
| **Box - Versão** | Todo merge na `main` | O título do PR vira a versão `vX.Y.Z` e a release com as notas ([workflow único](.github/workflows/versao.yml), semantic-release) |
| **Box - Pacote** | PR (validação) e merge que muda o que roda | Monta a imagem (ou o pacote do app) e guarda, **sem publicar** |
| **Largada - Produção** | Botão: Actions → Run workflow | Publica uma versão que já tem pacote, com aprovação no environment `production` |

**Regra de versão** (padrão do semantic-release):

| Tipo do título | Versão |
|---|---|
| `feat` | minor (1.2.0 → 1.3.0) |
| `fix`, `perf`, `revert` | patch (1.2.0 → 1.2.1) |
| `!` ou `BREAKING CHANGE` | major (1.2.0 → 2.0.0) |
| `chore`, `docs`, `ci`, `test`, `style`, `refactor`, `build` | não gera versão |

Mudou código que roda? Use `feat`, `fix` ou `perf`. Dependências (padrão do Renovate): `fix(deps)` para as de produção, `chore(deps)` para as de desenvolvimento e `ci(deps)` para as actions.

**Publicar:** Actions → **Largada - Produção** → Run workflow, com a versão vazia (= a mais nova). Um dos dois nomes do `CODEOWNERS` aprova no **#tech-largada** ou no GitHub. A Largada recusa publicar algo mais antigo do que está no ar.

**Voltar atrás:** a mesma Largada no modo `reverter` (volta para a revisão anterior, sem build). No app Android não há como voltar: corrija com um `fix` novo.

**Sites e painéis internos** (monaco-landing-page, lp-nivo, poseidon-dashboard) têm a Largada automática: publica sozinha no merge que muda o que vai para produção.

O guia completo (repositório a repositório, erros comuns e o que fazer) está na skill `monaco-empresa` do Claude: é só perguntar num chat.

## README de cada repositório

Todo repositório segue o [modelo de README](docs/README-modelo.md): o que é, status e dono, arquitetura (com diagrama), como rodar, como testar, como publicar, configuração, quando der problema, pergunte ao Claude e para saber mais.

## Repositório novo

1. **Crie a partir do modelo:** em [monaco-template-general](https://github.com/monaco-gg/monaco-template-general), clique em **Use this template**, sempre como **privado**. O repo já nasce com README no modelo, `AGENTS.md`, `CLAUDE.md`, `CODEOWNERS`, `dependabot.yml`, CI inicial, o `Box - Versão` e `.gitignore`.
2. **Configure o que o modelo não copia.** Rode uma vez, trocando `NOME`, a descrição e os tópicos:
   ```bash
   R=monaco-gg/NOME
   gh api -X PATCH repos/$R -F delete_branch_on_merge=true -F allow_squash_merge=true \
     -F allow_merge_commit=false -F allow_rebase_merge=false \
     -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY \
     -F has_wiki=false -F has_projects=false
   gh repo edit $R --description "Produto - o que é (stack)" --add-topic gameroom --add-topic ativo
   ```
   - **About:** formato `Produto - o que é (stack)`, sem nome de cliente.
   - **Tópicos:** o produto (`gameroom`, `feeeds`, `nivo`, `ads`, `site` ou `platform`) e o status (`ativo`, `manutencao` ou `desligado`).
3. **No primeiro PR:**
   - troque o dono e o revisor no `.github/CODEOWNERS`;
   - preencha o README e o `AGENTS.md`;
   - ligue no `dependabot.yml` os ecossistemas da stack;
   - ajuste à stack o job de validação do `Box - Testes` (o modelo já traz o juiz `Testes`, que é check obrigatório desde o primeiro PR).
4. **Quando for publicar algo:** siga o guia em `.github/workflows/LEIA-ME.md` do modelo (copiar o `Box - Pacote` e a `Largada - Produção` do repositório de referência), crie o environment `production` (revisores: os dois nomes do `CODEOWNERS`, só a `main`) e assine o repositório no #tech-largada:
   ```
   /github subscribe monaco-gg/NOME releases workflows:{name:"Largada - Produção"}
   ```

As regras da organização (PR obrigatório, checks `PR padrão` e `Testes`, bloqueio de repositório público) e os alertas do Dependabot valem sozinhos para todo repositório novo. A telemetria do GitHub (`infrastructure`) mostra todo dia o que estiver fora do padrão.
