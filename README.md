# ATHENA

> **Sabedoria e estratégia.** A deusa grega da sabedoria; a coruja é o símbolo dela.

ATHENA é uma custom ROM para Android 17 que junta:

| Camada | De onde vem | Como entra |
|---|---|---|
| **LineageOS 24** | [LineageOS](https://github.com/LineageOS) | base de tudo |
| **ZeroOne OS** | [ZeroOne-OS](https://github.com/ZeroOne-OS) | este manifest parte do manifest dela (`zero-17`) |
| **Infinity X** | [ProjectInfinity-X](https://github.com/ProjectInfinity-X) | OmniJaws e OmniStyle já incluídos; recursos do framework por cherry-pick |
| **Pentas** | [Yasvara](https://github.com/Yasvara/android_packages_apps_Pentas) | `snippets/athena-pentas.xml`, depois do port |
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
| `android_frameworks_base` (fork, você cria) | `frameworks/base` |
| `android_frameworks_native` (fork, você cria) | `frameworks/native` |

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `default.xml` | manifest da ZeroOne OS (LineageOS 24 + ZeroOne), sem mudanças além dos includes no fim |
| `snippets/lineage.xml`, `snippets/zeroone.xml` | vêm da ZeroOne OS |
| `snippets/athena.xml` | o que a ATHENA adiciona: vendor, Athena Center, OmniJaws, OmniStyle |
| `snippets/athena-pentas.xml` | Pentas, Rekam, FrameFX e os forks do framework; **comentado** no `default.xml` até o port ficar pronto |

## Sincronizar

```bash
mkdir athena && cd athena
repo init -u https://github.com/alexssandro56/athena_manifest -b athena-17 --git-lfs
# + o local manifest do seu aparelho (device tree, kernel, blobs) em .repo/local_manifests/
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

## Recursos do Infinity X e Pentas (port)

1. No GitHub, faça **Fork** de `ZeroOne-OS/android_frameworks_base` e de
   `ZeroOne-OS/android_frameworks_native` e crie neles o branch `athena-17` a partir de `zero-17`.
2. Numa árvore sincronizada:
   ```bash
   vendor/athena/tools/athena-port.sh frameworks/base
   vendor/athena/tools/athena-port.sh frameworks/native
   ```
   O script lista os commits da Yasvara (Pentas, Nada, FrameFX, Pantau) e do Infinity X
   que o LineageOS não tem. Escolha os commits, faça `git cherry-pick` e compile entre um e outro.
3. Copie `vendor/yasvara/pantau` da [Yasvara](https://github.com/Yasvara/android_vendor_yasvara)
   para `vendor/athena/pantau` (Apache-2.0, mantenha os créditos).
4. Descomente `snippets/athena-pentas.xml` no `default.xml` e defina
   `TARGET_INCLUDE_PENTAS := true` no produto do aparelho.

## Créditos

LineageOS, ZeroOne OS, Project Infinity X, Yasvara (Pentas, a partir do GameSpace de
chaldeaprjkt) e OmniROM (OmniJaws, OmniStyle). `git cherry-pick` preserva o autor original
dos commits: mantenha assim.
