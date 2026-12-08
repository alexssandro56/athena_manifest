# ATHENA

> **Sabedoria e estratégia.** A deusa grega da sabedoria; a coruja é o símbolo dela.

ATHENA é uma custom ROM para Android 17 que junta:

| Camada | De onde vem | Como entra |
|---|---|---|
| **LineageOS 24** | [LineageOS](https://github.com/LineageOS) | base de tudo |
| **ZeroOne OS** | [ZeroOne-OS](https://github.com/ZeroOne-OS) | este manifest parte do manifest dela (`zero-17`) |
| **Infinity X** | [ProjectInfinity-X](https://github.com/ProjectInfinity-X) | OmniStyle já incluído; o resto depende do framework dele (veja "Infinity X") |
| **Pentas** | [Yasvara](https://github.com/Yasvara/android_packages_apps_Pentas), versão da [ShadeDark](https://github.com/aospa-shadedark/android_packages_apps_Pentas) | `snippets/athena-pentas.xml`, depois do port do GameSpace |
| **ATHENA** | este projeto | `vendor/athena` e o app Athena Center |

- Versão: **1.0 "Aegis"** (o escudo de Atena)
- Branch: `athena-17`
- Produto: `athena_<device>`
- Propriedades: `ro.athena.*`

## Repositórios

| Repositório | Caminho na árvore |
|---|---|
| [athena_manifest](https://github.com/alexssandro56/athena_manifest) | este manifest |
| [android_vendor_athena](https://github.com/alexssandro56/android_vendor_athena) | `vendor/athena` |
| [android_packages_apps_AthenaCenter](https://github.com/alexssandro56/android_packages_apps_AthenaCenter) | `packages/apps/AthenaCenter` |

Forks da ZeroOne na organização [AthenaOs-onyx](https://github.com/AthenaOs-onyx), com as mudanças
da ATHENA no branch `athena-17` (o `zero-17` acompanha a ZeroOne):

| Repositório | Caminho na árvore |
|---|---|
| [android_frameworks_base](https://github.com/AthenaOs-onyx/android_frameworks_base) | `frameworks/base` |
| [android_packages_apps_Settings](https://github.com/AthenaOs-onyx/android_packages_apps_Settings) | `packages/apps/Settings` |
| [android_vendor_lineage](https://github.com/AthenaOs-onyx/android_vendor_lineage) | `vendor/lineage` |
| [android_packages_apps_Cloax](https://github.com/AthenaOs-onyx/android_packages_apps_Cloax) | `packages/apps/Cloax` |
| [android_packages_apps_LMOFreeform](https://github.com/AthenaOs-onyx/android_packages_apps_LMOFreeform) | `packages/apps/LMOFreeform` |
| [android_packages_apps_BypassCharging](https://github.com/AthenaOs-onyx/android_packages_apps_BypassCharging) | `packages/apps/BypassCharging` (só no onyx) |

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `default.xml` | manifest da ZeroOne OS (LineageOS 24 + ZeroOne), sem mudanças além dos includes no fim |
| `snippets/lineage.xml`, `snippets/zeroone.xml` | vêm da ZeroOne OS |
| `snippets/athena.xml` | o que a ATHENA adiciona: os forks da organização, vendor, Athena Center, OmniStyle, OmniJaws (clima), AxQuickLook e OptimizationEngine (Lunaris) |
| `snippets/athena-onyx.xml` | o aparelho (Xiaomi onyx): a árvore da ATHENA (`android_device_xiaomi_onyx-`, `lineage-24.0`), e vendor, kernel, módulos e devicetrees do `unmoved21`, mais o `hardware/xiaomi` do LineageOS |
| `snippets/athena-infinity.xml` | ThemeStore, Themes; **comentado** até o port |
| `snippets/athena-pentas.xml` | Pentas (da ShadeDark), em cima do GameSpace do `frameworks_base` |
| `snippets/athena-lockstyles.xml` | LockStyles (Lunaris) e o TensorFlow do Lunaris (`libtensorflowlite_jni`) |

## Sincronizar

```bash
mkdir athena && cd athena
repo init -u https://github.com/alexssandro56/athena_manifest -b athena-17 --git-lfs
# o onyx (árvore, kernel, blobs) já vem no manifest; outro aparelho vai em .repo/local_manifests/
repo sync -c -j$(nproc --all) --force-sync --no-tags
```

Enquanto os repositórios forem privados, o `repo` precisa da sua autenticação do GitHub
(`gh auth login` e depois `gh auth setup-git`).

## Compilar

```bash
source build/envsetup.sh
lunch athena_onyx-bp4a-userdebug   # confira o nome do release rodando "lunch" sem argumentos
m bacon -j$(nproc --all)
```

Precisa de Linux com ~400 GB livres e 32 GB+ de RAM (64 GB recomendado).

## Levar a ATHENA para um aparelho

No device tree, crie `athena_<device>.mk`:

```make
ATHENA_MAINTAINER := seu_nome
$(call inherit-product, device/<vendor>/<device>/lineage_<device>.mk)
$(call inherit-product, vendor/athena/config/common.mk)
PRODUCT_NAME := athena_<device>
```

e registre-o no `AndroidProducts.mk`.

## Infinity X

O Infinity X guarda os repositórios principais (`frameworks_base`, `packages_apps_Settings`,
`packages_apps_Launcher3`) no **Gitea** (`gitea.com/projectInfinity-x`), não no GitHub. Quase
todos os recursos dele (barra de status, QS, tela de bloqueio, personalizações) estão nesses
repositórios, por isso entram por cherry-pick no seu fork.

Situação dos repositórios do GitHub deles no branch `17`, olhando os imports e o `Android.bp`
de cada um:

| Repositório | Situação na ATHENA |
|---|---|
| `packages_apps_OmniStyle` | **incluído**: não usa nada do framework do Infinity |
| `packages_services_OmniJaws` (clima) | **incluído**; o `OmniJawsClient` está no PR #3 do `frameworks_base` (`ATHENA_INCLUDE_WEATHER`) |
| `packages_services_AxQuickLook` | **incluído** (`ATHENA_INCLUDE_QUICKLOOK`); o `ax_platform_hooks` está no `vendor/athena/sdk` |
| `packages_apps_ThemeStore` | precisa dos módulos `glide-*-prebuilt` da árvore deles → `athena-infinity.xml` |
| `packages_overlays_Themes` | ícones, fontes e formas; só aparecem com o Settings/ThemePicker deles → `athena-infinity.xml` |
| `packages_apps_Sandbox`, `packages_apps_AppLocker`, `packages_apps_LMOFreeform`, `packages_apps_ColumbusService` | a ZeroOne já traz esses apps |
| `packages_apps_GameSpace` | não incluído: o Pentas faz esse papel |
| `packages_apps_FaceUnlock` | precisa do HAL `vendor.aospa.biometrics.face` e de mudanças no framework |
| `packages_apps_Parts` | substitui o LineageParts; só faz sentido junto com o Settings deles |
| `packages_apps_TouchGestures`, `PocketMode`, `BtHelper`, `ParanoidSense`, `Pif`, `vendor_bcr`, `vendor_themes` | sem branch `17` |

## Port (Infinity X e Pentas)

1. Os commits da ATHENA vão no branch `athena-17` dos forks (veja "Repositórios"); o `zero-17`
   serve para acompanhar as atualizações da ZeroOne.
2. Numa árvore sincronizada:
   ```bash
   vendor/athena/tools/athena-port.sh frameworks/base
   vendor/athena/tools/athena-port.sh packages/apps/Settings
   vendor/athena/tools/athena-port.sh frameworks/native
   ```
   O script busca o Infinity X (Gitea ou GitHub, conforme o repositório) e a Yasvara, e lista os
   commits que o LineageOS não tem. Escolha os commits, faça `git cherry-pick` e compile entre um
   e outro.
3. **Infinity X:** com o `OmniJawsClient` e os recursos escolhidos no fork, descomente
   `snippets/athena-infinity.xml` no `default.xml` e defina `ATHENA_INCLUDE_INFINITY := true`
   no produto do aparelho.
4. **Pentas:** a ATHENA usa a versão da [ShadeDark](https://github.com/aospa-shadedark/android_packages_apps_Pentas)
   (branch `calcite`), que só precisa do GameSpace e do `PentasSessionBinder` no `frameworks_base`
   (commits do AOSPA ShadeDark portados num branch do fork, com PR). Depois do merge, descomente
   `snippets/athena-pentas.xml` e defina `TARGET_INCLUDE_PENTAS := true`.

## LockStyles

Os estilos de relógio da tela de bloqueio do Lunaris precisam de:

1. no `frameworks_base` da organização: os branches `athena-17-ax-platform`, `athena-17-ax-blur` e
   `athena-17-lockstyles` mesclados no `athena-17`;
2. `vendor/athena/sdk/ax_blur` (já está lá);
3. descomentar `snippets/athena-lockstyles.xml` no `default.xml` (traz o app e troca o
   `external/tensorflow` pelo do Lunaris, que cria a `libtensorflowlite_jni`) e rodar `repo sync`;
4. `ATHENA_INCLUDE_LOCKSTYLES := true` no produto do aparelho.

## Créditos

LineageOS, ZeroOne OS, Project Infinity X, Lunaris AOSP, AOSPA ShadeDark, Yasvara (Pentas, a partir
do GameSpace de chaldeaprjkt) e OmniROM (OmniJaws, OmniStyle). `git cherry-pick` preserva o autor original
dos commits: mantenha assim.
