## O quê
<!-- O que muda, em 1 a 3 frases. -->

## Por quê
<!-- O problema ou o objetivo. Link para a issue, a thread do Slack ou o doc. -->

## Como testei
<!-- Comandos, prints e onde testou (local, ambiente de teste). "Não testei" também é resposta, com o motivo. -->

## Risco e rollback
<!-- O que pode quebrar e como desfazer: reverter o PR, desligar a feature flag... -->

## Checklist
- [ ] Mudança específica de um cliente está atrás de feature flag
- [ ] Nenhum segredo no código; segredo novo vai para o Secret Manager
- [ ] Dado de usuário mascarado em logs, prints e exemplos (LGPD)
- [ ] Recurso novo no GCP com os 4 labels FinOps (`product`, `app`, `tenant`, `component`)
- [ ] README e docs atualizados, se mudou como rodar, testar ou publicar
