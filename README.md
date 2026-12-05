# Kotlin Master Boilerplate 🚀

**Entrada documental vigente — 05/12/2026:** [Knowledge Handoff mestre](https://github.com/sistemacodigolucrativo/Universal-Build/blob/main/docs/KNOWLEDGE-HANDOFF/00-LEIA-PRIMEIRO.md) · [Prompt autônomo de retomada](https://github.com/sistemacodigolucrativo/Universal-Build/blob/main/docs/KNOWLEDGE-HANDOFF/09-PROMPT-DE-RETOMADA.md) · [Inventário cronológico](https://github.com/sistemacodigolucrativo/Universal-Build/blob/main/docs/KNOWLEDGE-HANDOFF/10-INVENTARIO-DOCUMENTAL.md). A main dos três projetos está consolidada; CI pós-merge confirmado. Este README e demais manuais são fontes complementares; registros antigos de branches/PRs devem ser interpretados conforme o pacote mestre, que conserva suas versões originais. Homologação física das correções, AAB assinado final e publicação permanecem separadas.

**Estado vigente (04/12/2026):** `main` consolidada pela [PR #19](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/19). Seis formatos, carteira +1/+5 e AUD-001 a AUD-007 integrados; Base off por padrão. CI candidato aprovado; regressão física e AAB final pendentes. [Progresso vigente](docs/PROGRESSO-IMPLEMENTACOES.md). Os snapshots anteriores abaixo são históricos.

**Branch candidata vigente:** `integration/admob-final`. [PR consolidada #19](https://github.com/sistemacodigolucrativo/Kotlin-Master-Boilerplate/pull/19), seis formatos e correções preventivas, 52/52 core sincronizados com QR. CI e homologação de regressão pendentes; main preservada. [Progresso](docs/PROGRESSO-IMPLEMENTACOES.md).

**Base mestre estrutural para qualquer aplicativo Android Kotlin, sem copiar templates visuais ou acoplar regras de negócio.**

Projeto independente em **Kotlin + Jetpack Compose**, arquitetura **MVVM**, camadas **ui / domain / data**, **Koin**, **Room**, **Retrofit/OkHttp**, **Version Catalog**, **Gradle Kotlin DSL** e **JDK 17**.

> **Este projeto NÃO é uma fábrica de templates visuais.** É um ponto de partida de código para aplicativos de diferentes finalidades. Cada aplicativo precisa implementar suas próprias funcionalidades em módulos `:feature:*`, usando a mesma infraestrutura compartilhada.

**Estado vigente (04/12/2026):** [progresso, evidências e pendências](docs/PROGRESSO-IMPLEMENTACOES.md). Seis formatos demonstrados no QR Studio, Rewarded +1 e Intersticial Premiado +5 Coins com persistência confirmada; 46/46 core idênticos, CI 8/8 aprovado antes da atualização documental. Banner consolidado; demais formatos em PRs empilhadas na branch `implementation/admob-rewarded-interstitial`. Base off, sem IDs comerciais. Sem merge ou publicação.

## Estrutura invariável

```text
Kotlin-Master-Boilerplate/
├── app-config.properties              # Identidade, versões, SDK, API e marca
├── gradle/libs.versions.toml           # Todas as versões de bibliotecas e plugins
├── gradle/wrapper/                     # Gradle Wrapper verificado e commitado
├── app/                                # Bootstrap, flavors e navegação do app
├── core/
│   ├── common/                         # UiState, contratos e utilitários
│   ├── designsystem/                   # Color, Type, Shape, Dimens, Theme
│   ├── network/                        # Retrofit e OkHttp
│   ├── database/                       # Room, DAOs, migrações
│   └── ui/                             # Estados e componentes genéricos
├── feature/
│   └── home/                           # Exemplo MVVM: ui/domain/data
├── tools/                               # Alteração segura da configuração
├── tests/                               # Validações de configuração
└── .github/workflows/                  # CI Android e release segura
```

**Dependências:** `:app` pode integrar `:feature:*` e `:core:*`. Cada feature pode depender apenas de módulos `:core:*` (e bibliotecas externas); **uma feature não importa outra feature**. Não coloque regras de negócio em Composables.

## Criar um aplicativo a partir da Base Mestre — pelo celular

1. No GitHub, abra **Use this template → Create a new repository** (o proprietário precisa primeiro habilitar **Settings → General → Template repository**).
2. Abra `app-config.properties` no repositório derivado. Altere `appName`, `applicationId`, `versionCode`, `versionName`, `baseApiUrl`, `brandColor` e `iconName`. `minSdk`, `targetSdk` e `compileSdk` também ficam neste arquivo.
3. Se desejar, atualize o ícone `app/src/main/res/mipmap-anydpi/ic_launcher.xml`, `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` e o recurso de foreground. Ao escolher outro `iconName`, forneça o recurso correspondente; não deixe manifesto apontando para nome inexistente.
4. Implemente as telas e os casos de uso em `feature/<nome>/ui`, `domain`, `data`. Registre o módulo novo em `settings.gradle.kts` e a dependência no `:app`. Se usar rede, acrescente a permissão `android.permission.INTERNET` ao manifesto derivado.
5. Configure os módulos Koin no `:app` e as rotas tipadas Navigation Compose. Strings devem ficar em `res/values/strings.xml` e `res/values-pt-rBR/strings.xml`.
6. Na aba **Actions**, execute **Kotlin Master - Gate de compilacao**. A execução instala o Android SDK na nuvem, compila o APK `devDebug` e o AAB `prodRelease` sem precisar de computador.
7. Faça o download do APK em **Artifacts** e instale para testar no aparelho. Os testes de instrumentação precisam ser executados em emulador ou dispositivo; a compilação CI não os substitui.
8. Para publicação, configure os quatro secrets de assinatura no ambiente **release** do repositório derivado e execute **Kotlin Master - Release assinada**. Somente o AAB assinado deve ser enviado à Play Store.

Não é necessário renomear manualmente pacotes Kotlin: o **`applicationId` Android** é lido de `app-config.properties` pelo Gradle. É deliberadamente independente do `namespace` estável das classes do motor.

## Comandos equivalentes (opcional; nunca exigem Android Studio local)

```bash
./gradlew validateAppConfig
./gradlew :app:assembleDevDebug
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease
./gradlew :app:bundleProdRelease
./gradlew :app:bundleRelease
./gradlew :feature:home:testDebugUnitTest
./gradlew ktlintCheck detekt
```

Os comandos `assembleDebug`, `assembleRelease` e `bundleRelease` são agregadores de flavors. O aplicativo não usa nenhuma chave de assinatura em código; builds release **sem secrets geram AAB unsigned**, que **não pode ser publicado**.

### Flavors e pacotes

| Flavor | Application ID | Finalidade |
|---|---|---|
| `dev` | `<applicationId>.dev` | Depuração |
| `staging` | `<applicationId>.staging` | Homologação |
| `prod` | `<applicationId>` | Distribuição |

## Recursos padronizados

- **Design tokens:** `core/designsystem/theme/{Color,Type,Shape,Dimens,Theme}.kt`. Cor da marca chega pelo arquivo de configuração. Material You dinâmico é **opcional** e desativado por padrão.
- **Estado:** `StateFlow` e `UiState` imutáveis; estados de loading, vazio, offline e erro têm componentes com textos traduzidos.
- **Compatibilidade:** `WindowSizeClass`, layout adaptativo, edge-to-edge, alvo de toque 48dp e telas responsivas.
- **Segurança:** HTTPS obrigatório na configuração, cleartext bloqueado, backup desativado, R8 em release, sem permissão desnecessária ou logs de payload em produção.
- **Monetização:** módulo nativo opcional `:core:ads` integrado à Base Mestre, com expansões em PRs isoladas; `config/universal-build-admob.json` começa em `mode=off`. Analytics e crash reporting continuam fora do escopo. AdMob exige UMP/consentimento e ativação consciente por aplicativo.
- **Qualidade:** lint Android, testes de domínio e UI (instrumentados), ktlint e detekt. Dependabot para dependências e GitHub Actions.

## Assinatura segura

Cadastre **no projeto derivado**, preferencialmente em **Settings → Environments → release → Environment secrets**:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

A chave é decodificada em arquivo temporário no runner; não é commitada. É obrigatório proteger a chave de upload real e fazer backup seguro fora do GitHub. O workflow de release não deve rodar em pull requests não confiáveis.

## Configuração nativa AdMob via Universal Build

A base integra `:core:ads`, UMP e os seis formatos na branch funcional atual: Banner, Interstitial, Rewarded (+1 Coin), App Open, Native Advanced e Rewarded Interstitial (+5 Coins), dependentes da ativação por app. O módulo compartilhado não impõe regras do produto. **Nada é solicitado** com configuração padrão `off`. O arquivo `config/universal-build-admob.json` tem schema v1 e é editável pelo console Universal Build na **branch selecionada**. Em `dev/staging`, as unidades ativas usam os IDs oficiais de teste. Em `prod`, unidades reais são usadas apenas com `mode=live` e validação.

Para testar: selecione o repositório derivado e a branch de desenvolvimento no console, salve as opções, gere um APK `prodRelease` assinado para homologação física, com dispositivo de teste cadastrado no AdMob; use `devDebug` somente no CI/diagnóstico interno. A escolha de um formato no painel não inventa um ponto de exibição no app; intersticial e recompensado requerem UX apropriada e políticas de privacidade. Mudanças de config não atualizam o APK já instalado.

[Documentação do módulo](docs/ADMOB-NATIVO.md) · [Fluxo do console](https://github.com/sistemacodigolucrativo/Universal-Build/blob/implementation/admob-rewarded-interstitial/docs/CONSOLE-UX-ADMOB-PROGRESSO.md).

## Integração com o console Universal Build

A integração de build é fornecida por dois workflows instalados neste repositório: `.github/workflows/universal-build.yml` (despachado pelo console) e `.github/workflows/universal-sign.yml` (assinatura posterior de AAB). O terceiro workflow, `universal-build-integration.yml`, executa um smoke usando o mesmo motor externo para prevenir regressões.

1. Abra [Universal Build Console](https://sistemacodigolucrativo.github.io/Universal-Build/) e conecte sua conta GitHub com um PAT de escopo restrito e acesso ao repositório. Não compartilhe o PAT.
2. Selecione `Kotlin-Master-Boilerplate` na lista de projetos Android. O console reconhece `settings.gradle.kts`, `app/build.gradle.kts` e `app/src/main/AndroidManifest.xml`.
3. Selecione `Automático` no campo **Variante Android**, diretório `.`, módulo `app` e Java `17`.
4. Para APK de teste use **APK (debug)** → `assembleDevDebug`. Para AAB sem assinatura, use **AAB unsigned** → `bundleProdRelease`. O modo combinado compila ambos e coleta os arquivos da variante correta.
5. Abra o histórico no console para encontrar o run, os logs e os artefatos. O workflow de integração executa também um smoke cross-repo independente da interface, sem PAT no workflow.
6. Para assinar AAB: cadastre os quatro `ANDROID_KEYSTORE_*` secrets no repositório derivado e use o fluxo de assinatura. Sem secrets, a base **não** gera AAB pronto para publicação.

O motor Universal Build mantém compatibilidade com projetos Android sem flavors. A escolha explícita `dev/staging/prod` permite gerar uma única variante quando necessário.

**Validação:** a compilação local do Kotlin Master pelo seu próprio GitHub Actions foi aprovada. O workflow `universal-build-integration.yml` é o gate para provar que o motor externo consegue produzir ambos os artefatos. Um teste de clique autenticado na interface GitHub Pages requer a sessão GitHub do proprietário; não é substituído pelo smoke.

## Documentação

- [Arquitetura](docs/ARQUITETURA.md)
- [Integração operacional com Universal Build](docs/INTEGRACAO-UNIVERSAL-BUILD.md)
- [Matriz de compatibilidade e limitações](docs/COMPATIBILIDADE-E-TESTES.md)
- [Changelog](CHANGELOG.md)
- [Licença Apache-2.0](LICENSE)

**Condição de pronto:** apenas declare este template compilável depois de um CI realmente aprovado. Testes em fabricantes/ROMs e Play Store necessitam de evidência externa.
