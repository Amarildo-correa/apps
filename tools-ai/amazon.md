# Ferramentas Amazon (Vega OS / Fire TV)

Inventário das ferramentas da Amazon nesta máquina, levantado em 2026-12-11. Cobre o ambiente WSL `vega-teste` e as skills e MCPs carregados no Claude Code.

## Sumário

1. [SDK e CLI](#1-sdk-e-cli)
2. [Dispositivo virtual (VVD)](#2-dispositivo-virtual-vvd)
3. [MCP: ADBT](#3-mcp-adbt)
4. [Skills da Amazon](#4-skills-da-amazon)
5. [Skills relacionadas (próprias)](#5-skills-relacionadas-próprias)
6. [Pacotes e runtimes](#6-pacotes-e-runtimes)
7. [Plugins](#7-plugins)
8. [Comandos úteis](#8-comandos-úteis)

---

## 1. SDK e CLI

| Item | Valor |
|---|---|
| SDK | Vega SDK `2.0.15159` (canal `main`) |
| CLI | Vega CLI `1.4.10` |
| Instalado em | 2026-12-10 |
| Distro | WSL `vega-teste` |
| Raiz do SDK | `/home/dev/vega/sdk/vega-sdk/main/2.0.15159` |
| Config | `/home/dev/vega/config.json` |
| Binários do CLI | `/home/dev/vega/bin`: `vega`, `kepler`, `vvman` |

### Grupos de comandos do `vega`

| Grupo | Comandos |
|---|---|
| Desenvolvimento | `build`, `clean`, `device`, `exec`, `platform`, `project`, `run-app`, `which`, `virtual-device` |
| Raiz | `devmode`, `env`, `exec`, `update` |
| Gestão do SDK | `sdk config`, `sdk install`, `sdk link`, `sdk list-installed`, `sdk list-remote`, `sdk uninstall`, `sdk use` |

> `kepler` é o nome antigo do CLI e continua instalado como alias.

## 2. Dispositivo virtual (VVD)

- Comando: `vega virtual-device {start | status | stop}`.
- Estado na última verificação: parado (`running: false`).
- Dispositivos físicos: `vega device list` retornou "No devices found".
- Arquivos do VVD:
  - `vvd/bin/virtualdevice`
  - `vvd/images/tv`
  - `vvd/instances`
- Gerenciador: `vvman` (log em `/home/dev/vega/vvm`).
- Ferramentas auxiliares: `vda` e `vpt`, acessíveis por `vega which <nome>`.

## 3. MCP: ADBT

**`amazon-devices-buildertools-mcp`**

- Pacote npm: `@amazon-devices/amazon-devices-buildertools-mcp@latest`.
- Transporte: `stdio`, executado via `npx -y`.
- Configurado em `/home/dev/.claude.json`, dentro do WSL.

| Ferramenta | Função |
|---|---|
| `set_project_context` | Define o projeto Vega em uso |
| `search_documentation` | Busca na documentação oficial |
| `list_documents` | Lista os documentos disponíveis |
| `read_document` | Lê um documento |
| `read_asset` | Lê um asset da documentação |
| `verify_workflow` | Verifica um fluxo de trabalho |
| `report_workflow_status` | Reporta o status de um fluxo |
| `analyze_perfetto_traces` | Analisa traces de performance do Perfetto |
| `get_app_hot_functions` | Lista as funções que mais consomem CPU |
| `symbolicate_acr` | Simboliza relatórios de crash |

## 4. Skills da Amazon

As skills ficam em `/home/dev/.claude/skills` (WSL). O prefixo `amazon-devices-` foi omitido nas tabelas.

### 4.1 Vega: base e ciclo de vida

| Skill | Uso |
|---|---|
| `vega-setup-sdk` | Instala e configura o SDK e o CLI |
| `vega-developer-mode-init` | Ativa o modo desenvolvedor no Fire TV |
| `vega-build-and-run` | Build, deploy, Metro e Fast Refresh |
| `vega-app-manifest` | `manifest.toml`: pacote, capabilities e privileges |
| `vega-best-practices` | Boas práticas e armadilhas comuns |
| `vega-app-performance` | Re-renders, jank, launch, latência e hot functions |

### 4.2 Vega: interface e navegação

| Skill | Uso |
|---|---|
| `vega-focus-management` | D-Pad, `TVFocusGuideView` e `FocusManager` |
| `vega-navigation` | Navegação stack, tab e drawer |
| `vega-ui-components` | Componentes nativos, como Carousel |

### 4.3 Vega: mídia e acessibilidade

| Skill | Uso |
|---|---|
| `vega-media-player` | MSE/EME, DRM e `VideoPlayer` |
| `vega-media-diagnosis` | Falhas de manifest e de live/DVR |
| `vega-caption-settings` | Legendas conforme o sistema |
| `vega-webview-caption-settings` | Legendas dentro de WebView |
| `vega-audio-description` | Audiodescrição conforme o sistema |
| `vega-webview-audio-description` | Audiodescrição dentro de WebView |
| `vega-matter-casting` | Matter Casting |

### 4.4 Vega: migração e upgrade

| Skill | Uso |
|---|---|
| `vega-app-migration` | Migra app Fire TV/FOS para Vega |
| `vega-rn-upgrade` | Sobe a versão do React Native |
| `vega-sdk2-api-migration` | Sai das APIs removidas no SDK 2.0 |

### 4.5 Fire TV Android

| Skill | Uso |
|---|---|
| `android-sdk-uplevel` | Sobe o `targetSdk` da API 30 à 36 |
| `scalable-ui-audit` | Audita a prontidão para outras resoluções |

## 5. Skills relacionadas (próprias)

| Skill | Uso |
|---|---|
| `vega-os-dev` | Ciclo completo no VVD, WSL `vega-teste`, ADBT e atualização do SDK |
| `vega-multi-tv-migration` | Migra para monorepo multiplataforma (Android TV, Apple TV) |

## 6. Pacotes e runtimes

### Pacotes do SDK

- 104 pacotes em `packages/`.
- Famílias visíveis: `APMF2*`, `KeplerCLI*` e `Kepler*Interface`.
- Exemplos de interfaces: `KeplerA11ySettingsInterface`, `KeplerAppInterface`, `KeplerAudioInterface`, `KeplerBluetoothInterface`, `KeplerCryptoInterface`, `KeplerFileSystemInterface`, `KeplerGeolocationInterface`.
- Extensões do CLI: `KeplerCLIDebuggingTools`, `KeplerCLIHeaptrack`, `KeplerCLIKeplerDebug`, `KeplerCLISimpleperf`, `KeplerCLITelemetryService`.

### Runtimes embutidos no SDK

| Runtime | Observação |
|---|---|
| `node` | `node`, `npm` e `npx` próprios do SDK |
| `python` | Usado pelas ferramentas do SDK |

### Ambiente do WSL

| Item | Versão |
|---|---|
| Node.js | `v24.24.0` |
| npm | `11.21.3` |
| Pacotes npm globais | `corepack` e `npm` apenas |
| Pacotes JS do app | `@amazon-devices/*`, instalados por projeto |

## 7. Plugins

- Não há plugin da Amazon instalado.
- Não existe `/home/dev/.claude/plugins` no WSL.
- A integração acontece por MCP (ADBT) e skills.

## 8. Comandos úteis

```bash
# Versões
vega --version
vega sdk list-installed
vega sdk list-remote

# Projeto e build
vega project --help
vega build
vega clean

# Dispositivo virtual
vega virtual-device start
vega virtual-device status
vega virtual-device stop

# Instalar e abrir um app
vega run-app <pacote> [appId]

# Localizar ferramentas do SDK
vega which vda
vega which vpt

# Atualizações
vega update
vega sdk install
```

> Rode os comandos dentro do WSL: `wsl -d vega-teste`. Se `vega` não for encontrado, use `export PATH=$HOME/vega/bin:$PATH`.
