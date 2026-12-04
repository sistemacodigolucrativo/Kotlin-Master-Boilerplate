# Arquitetura mestre

Fluxo de dependências permitido:

```
:app ---> :feature:home ---> :core:common / :core:ui / :core:designsystem
  +----> :core:network / :core:database / :core:ads
```

Não introduza dependências de feature para feature. Componentes visuais genéricos vão em `:core:ui`; estilos e valores semânticos exclusivamente em `:core:designsystem`. A funcionalidade exemplo `:feature:home` demonstra separação de `ui` (Compose + ViewModel), `domain` (interface e use cases) e `data` (implementação de repositório). Estado é imutável e exposto via `StateFlow`, eventos são encaminhados ao ViewModel.

A configuração da identidade fica em `app-config.properties`. `namespace` Kotlin do template permanece estável; o `applicationId` Android muda via Gradle sem renomear pacotes do código-fonte.

Ambientes: `dev` com package `.dev`, `staging` com `.staging`, `prod` sem sufixo.

`core:network` disponibiliza Retrofit/OkHttp com timeout e logging BASIC apenas em debug. O manifesto Android atual declara INTERNET para serviços integrados como AdMob; a configuração off impede solicitações publicitárias. Apps derivados devem revisar permissões efetivamente necessárias.

`core:database` inclui Room, o schema inicial `saved_items` e `DatabaseMigrations.ALL`, vazio na versão 1. Evolução de schema exige uma migração declarada por versão e testes. Não usar fallbackToDestructiveMigration em produção.

O próprio app é deliberadamente mínimo; o foco é provar compilação, isolamento, layout adaptativo, tokens, DI e padrão de código.

`:core:ads` concentra SDK Next-Gen, consentimento UMP, AdMobConfig, runtime, banner, guardas de frequência, AppOpenController/Gate, NativeAdPanel/Card/Lease e RewardedInterstitialController/NaturalAdRotation. A coordenação de tela cheia e frequência compartilhada evita concorrência prevista; regressões ainda precisam ser validadas. CoinWallet/CoinLedger usam SharedPreferences locais e StateFlow, RewardOnce protege evento repetido; crédito atômico de +1 Rewarded ou +5 Intersticial Premiado usa a mesma carteira. RewardedWalletPanel é UI opt-in; MainActivity controla gatilhos/ciclo de vida, o domínio do produto não depende do anúncio para executar funções atuais. Universal Build somente salva JSON/compila. Ver [mapa de integração e estado](PROGRESSO-IMPLEMENTACOES.md).
