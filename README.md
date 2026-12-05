<p align="center">
  <a href="https://github.com/qubexa-ide/qubexa-releases"><img src="resources/readme/icon.png" width="128" alt="Qubexa IDE"></a>
</p>

<h1 align="center">Qubexa IDE</h1>

<p align="center">
  An AI code editor that runs on your own model, key or subscription.<br>
  No account and no proxy server in between.
</p>

<p align="center">
  <a href="https://github.com/qubexa-ide/qubexa-releases"><b>github.com/qubexa-ide/qubexa-releases</b></a>
  &nbsp;·&nbsp;
  <a href="#quick-setup">Install</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/qubexa-ide/qubexa-releases/releases/latest">Download</a>
</p>

<p align="center">
  <a href="#download"><img alt="macOS, Windows and Linux" src="https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux-555?style=flat-square"></a>
  <a href="LICENSE.txt"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-555?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/qubexa-ide/qubexa-releases"><img src="resources/readme/screenshot.webp" width="100%" alt="Qubexa IDE with a Cmd K edit in cart.ts: the old line in red, the new one in green, Accept and Reject above it, and the model picker in the chat panel."></a>
</p>

Qubexa IDE is a fork of [Code - OSS](https://github.com/microsoft/vscode) with an agent, Tab completion and inline editing built in. It is laid out the way Cursor is, so the habits carry over: Cmd+K edits in place, Cmd+L sends your selection to the agent, Tab finishes the line. Your VS Code extensions, themes and settings work as they always did.

What sets it apart is who you pay. Point it at an API key, a model running on your machine, or the Claude Code, Codex, Grok or Gemini CLI you are already signed in to. Requests go straight from your computer to that provider.

## Quick setup

**macOS and Linux**

```sh
curl -fsSL https://raw.githubusercontent.com/qubexa-ide/qubexa-releases/main/install.sh | sh
```

**Windows** (PowerShell)

```powershell
irm https://raw.githubusercontent.com/qubexa-ide/qubexa-releases/main/install.ps1 | iex
```

The script picks the build for your system and processor from the latest release and installs it: the app in Applications on macOS, the `.deb` or `.rpm` on Linux (or a portable copy in `~/.local` when neither fits), the per user setup on Windows. Set `Qubexa_VERSION=v0.1.0` to install a specific release.

Then open Qubexa IDE and pick a model on the start screen: a subscription you are signed in to, a local model, or an API key. New versions show up as a notice in the app; Update installs them on restart, and Enable auto updates lets later versions download in the background and install when you quit.

## Download

Prefer to install by hand? Grab the latest build from [Releases](https://github.com/qubexa-ide/qubexa-releases/releases).

| Platform | Files |
|---|---|
| macOS | `Qubexa-IDE-<version>-macos-arm64.dmg` (Apple Silicon), `Qubexa-IDE-<version>-macos-x64.dmg` (Intel) |
| Windows | `Qubexa-IDE-<version>-windows-x64-setup.exe` or `...-windows-arm64-setup.exe`, or a portable `.zip` |
| Linux | `Qubexa-IDE-<version>-linux-x64.deb`, `.rpm` or `.tar.gz`, the same for `arm64` |

Builds are not signed yet, so the first launch of a downloaded file needs one extra step. The install commands above skip it.

- **macOS:** open the app once, then System Settings > Privacy & Security > Open Anyway.
- **Windows:** on the SmartScreen prompt, choose More info > Run anyway.

## Features

<table>
  <tr>
    <td width="150"><b>Agent</b></td>
    <td>Reads and searches your code, edits files and runs commands. Four modes: Agent, Plan, Debug and Ask. You choose how much it may run on its own: ask every time, an allowlist, Auto (it asks before deleting, installing or going online) or full access, and how hard the model thinks, from Off to Max.</td>
  </tr>
  <tr>
    <td><b>Tab</b></td>
    <td>Completions over several lines as you type, from a fill in the middle model such as Codestral or an Ollama coder model, or from a fast chat model.</td>
  </tr>
  <tr>
    <td><b>Cmd+K</b></td>
    <td>Describe a change and watch the diff stream into the file. In the terminal, a sentence becomes a command. VS Code's own Cmd+K chords still work.</td>
  </tr>
  <tr>
    <td><b>Review</b></td>
    <td>Every edit is a diff you keep or undo per hunk, per file or all at once. Every message is a checkpoint you can restore.</td>
  </tr>
  <tr>
    <td><b>Context</b></td>
    <td><code>@</code> files, folders, symbols, git changes, lints, terminal output, docs, the web and earlier chats, or paste images. A local index of your codebase powers semantic search.</td>
  </tr>
  <tr>
    <td><b>Rules and MCP</b></td>
    <td>Rules from <code>.qubexa/rules</code>, <code>AGENTS.md</code> and <code>CLAUDE.md</code>, your own slash commands, and any MCP server. Cursor projects work as they are.</td>
  </tr>
  <tr>
    <td><b>Help</b></td>
    <td>Ask how anything in the app works and it takes you to the right setting or page. Common questions are answered instantly, without a model.</td>
  </tr>
  <tr>
    <td><b>Menu bar</b></td>
    <td>A small panel next to the clock: hand a task to the agent in any project, or jump to an open window.</td>
  </tr>
</table>

## Models

| Source | Examples |
|---|---|
| Free | OpenCode's free models with no account, installed in one click; free keys from OpenRouter, Groq, Google Gemini, NVIDIA, Z.ai, Mistral and SambaNova |
| Subscription | Claude Code, Codex CLI, Grok CLI, Gemini CLI |
| Local | Ollama, LM Studio or any OpenAI compatible server, on this computer or another on your network. **Run a Model on This Computer** checks your memory and graphics card, lists the models that fit and installs Ollama plus the model in one click |
| API key | Anthropic, OpenAI, Google Gemini, OpenRouter, DeepSeek, xAI, Mistral, Groq, NVIDIA, Z.ai, SambaNova, Alibaba Cloud Model Studio (Singapore) |

A subscription runs the CLI you already use in the background, so you keep Qubexa IDE's chat, review and checkpoints while the work counts against your plan. With a free key connected, Free (auto) moves to another free model when one hits its limit. API keys stay in your system keychain.

### Codebase index

Semantic codebase search needs an embedding model, set in **Settings > Indexing**. `auto` uses an OpenAI key, then a Gemini key, then an embedding model it finds on Ollama, LM Studio or your custom server. To pick one yourself, write `provider/model`:

| Backend | Embedding model setting |
|---|---|
| OpenAI | `openai/text-embedding-3-small` |
| Google Gemini | `google/gemini-embedding-001` |
| Ollama | `ollama/nomic-embed-text` |
| LM Studio | `lmstudio/text-embedding-nomic-embed-text-v1.5` |
| Any OpenAI compatible server (vLLM, llama.cpp, LiteLLM, LocalAI) | `custom/<model id>`, with the server address in **Settings > Models > Custom**, for example `http://localhost:8000/v1`, and a key there if it needs one |

The Status line under Indexing tells you why nothing is indexed, for example when no model was found or the server did not answer. Without an embedding model, search falls back to plain text matching. Files are only sent off your computer and local network after you allow it, and never from a folder in Restricted Mode.

## Architecture

Qubexa IDE is a fork of Code - OSS 1.143.1. The fork's own code sits beside the upstream tree: a built-in extension for the AI features, a small workbench contribution for the parts an extension cannot draw, and a Rust CLI. There is no Qubexa backend; requests go from your machine straight to the model provider, local server or installed agent CLI.

```mermaid
flowchart TB
  subgraph ui["Webviews (React)"]
    chat["Chat and agent panel"]
    set["Settings panel"]
    free["Free model start screen"]
  end

  subgraph ext["Extension host: extensions/qubexa"]
    proto["shared/protocol.ts: webview messages"]
    services["services.ts: registry, context, index, MCP, CLI"]
    agent["agent: loop, modes, tools"]
    prov["providers: Anthropic, OpenAI, Gemini, Ollama, LM Studio, custom"]
    cli["cliAgents: Claude Code, Codex, Grok, Gemini CLI, OpenCode"]
  end

  subgraph core["Workbench core"]
    cmdk["Cmd+K box and inline diff<br/>src/vs/workbench/contrib/qubexa"]
    tray["Menu bar panel<br/>src/vs/code/electron-main"]
  end

  chat --> proto
  set --> proto
  free --> proto
  proto --> services
  services --> agent
  services --> prov
  services --> cli
  cmdk <--> agent
  tray --> agent
  prov --> net["Model APIs and local servers"]
  cli --> subs["Installed CLIs on your own subscription"]
```

The extension host and the webviews only talk through the messages in `src/shared/protocol.ts`; the workbench contribution calls back into the host through the `_Qubexa.*` commands. API keys stay in the OS keychain, and the index, settings and notices live under `~/.qubexa`.

### Folder structure

```
extensions/qubexa/                   the AI extension: host, webviews and its own esbuild
  src/agent/                         chat controller, agent loop, modes, tools
  src/providers/                     model providers and the request and stream types
  src/cliAgents/                     Claude Code, Codex, Grok, Gemini CLI, OpenCode adapters
  src/connect/                       first run: local servers and API keys
  src/context/                       @ mentions, rules, picked browser elements
  src/indexing/                      codebase index and embedding backends
  src/inline/ + src/tab/             Tab completion and Cmd+K parsers, no vscode import
  src/edits/                         checkpoints and review
  src/settings/                      settings panel, host side
  src/mcp/ + src/scm/ + src/report/  MCP config, commit messages, Report a Problem
  src/update/ + src/notices/         update check and the in-app notice feed
  src/help/                          Help mode: manual, instant answers, in-app links
  src/migrate/                       import from VS Code or Cursor
  src/terminal/                      terminal Cmd+K
  src/shared/ + src/services.ts      webview protocol and the service bag
  webview/src/chat/                  chat and agent UI
  webview/src/settings/              settings UI
  webview/src/free/                  free model start screen
  webview/src/common/                shared components, icons and styles
src/vs/workbench/contrib/qubexa/     Cmd+K box and inline diff inside the editor
src/vs/code/electron-main/           menu bar panel
cli/                                 Rust CLI launcher (code-cli)
copilot_shim/                        Rust shim for GitHub's Copilot CLI
build/                               build scripts, Inno Setup and the deb/rpm templates
resources/                           icons, appdata and the AppX manifest
scripts/qubexa/                      packaging, end to end scenarios and release upload
docs/qubexa/                         architecture, roadmap and the free provider list
.github/workflows/                   release and updater tests
```

See [ARCHITECTURE.md](docs/qubexa/ARCHITECTURE.md) for the webview message flow, the diff model and the build, and [ROADMAP.md](docs/qubexa/ROADMAP.md) for work that is planned but not started.

## Development

<details>
<summary><b>Build from source</b></summary>
<br>

You need Node 24 (see `.nvmrc`) and the usual [VS Code build prerequisites](https://github.com/microsoft/vscode/wiki/How-to-Contribute#prerequisites).

```sh
npm ci
npm run compile
./scripts/code.sh
```

The AI extension builds on its own and is bundled into the app:

```sh
cd extensions/qubexa
npm ci
node .esbuild.mts --watch
```

Package a macOS build with `./scripts/qubexa/package-mac.sh arm64`. End to end scenarios that drive a real window live in `scripts/qubexa/scenarios`; `./scripts/qubexa/test-all.sh` runs them all.

</details>

## Privacy

There is no account and no server between you and your models: requests go from your computer straight to the provider, and API keys stay in your system keychain. Qubexa IDE sends nothing about you or your copy: no install count, no analytics and no crash reports. The only requests it makes are the ones you cause (your model, the update check on GitHub, the extension gallery when you open it) and the optional news feed, which nothing is sent back to. Report a Problem opens a prefilled GitHub issue in your browser, with only the app details it lists (version, system, model and mode, the error with home folders removed); you read it and submit it yourself. Never code, chats or keys.

## Contributing

Issues and pull requests are welcome. Run `npm run typecheck` in `extensions/qubexa` before opening one, and keep changes to upstream VS Code files small so newer Code - OSS releases merge cleanly.

## Releasing

The version in `extensions/qubexa/package.json` is the version of the app: the updater compares against it, the release files are named after it, and Settings > General > Updates shows it.

```
cd extensions/qubexa
npm version 1.6.2 --no-git-tag-version
cd ../..
git commit -am "Version 1.6.2"
git push origin main
git tag v1.6.2
git push origin v1.6.2
```

Then run **Release build** in Actions with `tag` set to the new tag and `only` to the targets wanted: `windows-x64` for a quick one, `all` builds six and takes two hours or more. The job uploads to a **draft** release in [qubexa-releases](https://github.com/qubexa-ide/qubexa-releases), which needs the `RELEASES_TOKEN` secret, a fine-grained token with Contents: read and write on that repo. Publishing the draft is manual on purpose: the updater reads `/releases/latest`, so nothing reaches users until Publish is pressed.

## License

[MIT](LICENSE.txt) © 2026 PT. Karya Langit Digital (Qubexa IDE).<br/>
Built on [Code - OSS](https://github.com/microsoft/vscode) by Microsoft, also MIT.

The MIT license covers the code. The Qubexa IDE name and logo belong to PT. Karya Langit Digital, and Code - OSS, Visual Studio Code and GitHub Copilot are trademarks of Microsoft Corporation.

If you like Qubexa IDE, a star on [GitHub](https://github.com/qubexa-ide/qubexa-releases) means a lot.
