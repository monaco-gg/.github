# Como contribuir nos repositórios da Monaco

Vale para todos os repositórios da organização, a menos que o próprio repositório tenha um `CONTRIBUTING.md`.

## Fluxo

1. **Branch a partir da principal**, com o nome `tipo/assunto-curto`: `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/`, `perf/`, `ci/`.
2. **Um PR por assunto.** PR pequeno é revisado rápido; se passou de ~400 linhas, veja se dá para dividir.
3. **Título do PR em Conventional Commits:** `tipo(escopo): descrição no imperativo`. Ex.: `fix(login): reenvia o link quando o SMS falha`. O título vira a mensagem do commit (merge por squash). Tipos: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `ci`, `build`, `style`, `revert`; o escopo é opcional.
4. **Descrição pelo template:** O quê, Por quê, Como testei, Risco e rollback, cada uma com conteúdo. Trabalhamos assíncronos: quem revisa precisa entender o PR sem reunião. Pela linha de comando, `gh pr create --body-file` (nunca `--fill`).

   **Os itens 3 e 4 são obrigatórios:** o check `PR padrão` roda em todo PR e barra o merge se o título ou a descrição estiverem fora do padrão. Para corrigir, edite o título ou a descrição e clique em **Re-run jobs** no check (editar não roda o check sozinho; fechar e reabrir o PR também funciona). PRs de bots (Dependabot) só precisam do título.
5. **CI verde antes do merge.** Teste quebrado não entra.
6. **Merge por squash**, e a branch é apagada sozinha depois do merge.
7. **Publicação em anéis:** primeiro o ambiente de teste, depois os clientes, com aprovação.

## Regras da casa

- Nada de push direto na branch principal.
- Segredos nunca no código, no chat ou em arquivo: só no Secret Manager.
- Dado de usuário sempre mascarado fora do sistema (ex.: `55219****6283`).
- Mudança de um cliente vai atrás de feature flag por cliente.
- Ação destrutiva ou de permissão (apagar, IAM, firewall, DNS) só com confirmação explícita de um dono.

## Commits

Conventional Commits também nos commits: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `ci`, `build`. Commit feito com o Claude leva o `Co-Authored-By` dele.

## README de cada repositório

Todo repositório segue o [modelo de README](docs/README-modelo.md): o que é, status e dono, arquitetura (com diagrama), como rodar, como testar, como publicar, configuração, quando der problema, pergunte ao Claude e para saber mais.
