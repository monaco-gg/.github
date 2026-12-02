# Modelo de README

Todo repositório da Monaco tem um README com estas 10 seções, nesta ordem e com estes títulos. Copie o bloco abaixo e troque os comentários pelo conteúdo. Seção que não se aplica fica com uma linha explicando o porquê (ex.: "Não publica: biblioteca interna"), nunca vazia.

O README é para pessoas. Instruções específicas para agentes de IA ficam no `AGENTS.md`, que aponta para cá.

---

~~~markdown
# <nome do repositório>

<!-- Uma frase: o que é. Igual à descrição (About) do repositório. -->

## O que é e para quem
<!-- 2 a 3 linhas: o produto, para quem é e o que o usuário final vê. -->

## Status e dono
- **Status:** ativo / manutenção
- **Dono:** <pessoa>
- **Revisão de PR:** <pessoa>
- **Slack:** #<canal>

## Arquitetura
<!-- Diagrama em Mermaid (o GitHub desenha sozinho) e, abaixo, os componentes em uma lista curta. -->

```mermaid
flowchart LR
  usuario[Usuário] --> lb[Load balancer]
  lb --> web[Cloud Run: web]
  web --> api[Cloud Run: api]
  api --> db[(Banco)]
```

**Depende de:** <!-- bancos, APIs externas, outros repositórios -->

## Como rodar local
<!-- Pré-requisitos (versões) e os comandos, de clonar até ver funcionando. -->

## Como testar
<!-- Comandos de teste e o que o CI roda em cada PR. -->

## Como publicar
<!-- Ambientes, URLs, deploy em anéis e quem aprova. -->

## Configuração
<!-- Variáveis de ambiente, feature flags e o NOME dos segredos no Secret Manager. Nunca os valores. -->

## Quando der problema
<!-- Onde ver logs, alertas e painéis; link para runbooks. -->

## Pergunte ao Claude
<!-- Perguntas que o Claude responde sobre este projeto (números da base analytics, como fazer algo aqui), em tabela "Pergunte | De onde vem", e como ligar o conector. Sem dado pessoal nem número no README: só as perguntas. -->

## Para saber mais
<!-- docs/, decisões de arquitetura (docs/adr/), AGENTS.md. -->
~~~
