# Changelog

## [Não lançado] — consolidação na main (04/12/2026)
- PR #19 mesclada preservando histórico; seis formatos, carteira e correções preventivas integrados. CI candidato aprovado, testes pós-merge e homologação física pendentes. Sem publicação.

## [Não lançado] — candidato de consolidação (04/12/2026)
- AUD-001 a AUD-007: consentimento, invalidação por geração, fullscreen, cooldown persistido, renovação Native, isolamento Debug e safe drawing. IDs e +1/+5 preservados. PR #19 em draft, CI/regressão pendentes. [Progresso](docs/PROGRESSO-IMPLEMENTACOES.md).

## [Não lançado] — homologação funcional concluída (04/12/2026)

- Seis formatos demonstrados no QR Studio; introdução do Intersticial Premiado capturada, +5 Coins e persistência confirmados pelo responsável. Rewarded comum +1 preservado.
- CI 8/8 nos HEADs auditados; APK PROD 47320241445 aprovado, artifact 15833306373; 46/46 core idênticos.
- Pendentes testes negativos, regressões, conformidade, configuração remota do prêmio e consolidação autorizada. Não é lançamento público. [Mapa vigente](docs/PROGRESSO-IMPLEMENTACOES.md).

Os registros anteriores abaixo são históricos, inclusive recompensa inicial +1 do Intersticial Premiado e CI ainda pendente.

## [Não lançado] — recompensas diferenciadas (04/12/2026)
- Rewarded comum +1 Coin; Intersticial Premiado +5 Coins, tela e confirmação sincronizadas, crédito atômico e testes. Configuração AdMob externa precisa de quantidade 5 e item Coin. Sem alteração da carteira persistente ou frequência. CI e homologação pendentes.

## [Não lançado] — Intersticial premiado (Beta), 04/12/2026
- Sexto formato opcional, introdução com recusa, alternância e cooldown compartilhados, exclusão de fullscreen, mesma carteira de 1 Coin por callback. Nativo demonstrado; saldo zero anterior e status bar pendentes de investigação. CI e homologação do novo formato pendentes. [Progresso](docs/PROGRESSO-IMPLEMENTACOES.md).

## [Não lançado] — Native avançado (04/12/2026)
- Novo slot NativeAdView/MediaView, tema e atribuição, consentimento e descarte, configuração opcional v1. Sem Coins. CI e homologação física pendentes. [Progresso](docs/PROGRESSO-IMPLEMENTACOES.md).

## [Não lançado] — 04/12/2026
- Banner: recuperação UMP, inicialização única, rodapé adaptativo, navegação e contraste; consolidado em main.
- Interstitial: transições naturais, três ações elegíveis, cooldown 120s, cache e testes.
- Rewarded: opt-in, 1 Coin por evento, carteira local persistente, débito futuro, proteção de duplicidade e contraste do saldo.
- App Open: retorno quente 60s, intervalo 300s, cache, separação 30s, coordenação de tela cheia e banner; contrato v1 opcional.
- CI e homologações QR Studio mapeados, padrão APK prodRelease assinado, backlog Revisar depois preservado. Três últimas etapas em PRs abertas; não é lançamento público.
- [Evidências e estado completo](docs/PROGRESSO-IMPLEMENTACOES.md).

## [0.1.0] — 2026-11-20
- Estrutura Kotlin + Jetpack Compose independente e modular.
- MVVM, Koin, Room, Retrofit/OkHttp, temas semânticos e navegação tipada.
- Flavors dev/staging/prod e configuração centralizada.
- Automação de testes, qualidade, APK e AAB; assinatura release restrita a GitHub Secrets.
