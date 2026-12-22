# Homebrew tap for Codex Router

Install [Codex Router](https://github.com/zpresende/codex-router) on macOS with Homebrew. The [formula](Formula/codex-router.rb) downloads the Apple Silicon or Intel binary from a tagged GitHub release and checks its SHA-256 digest.

## Install

```sh
brew install zpresende/tap/codex-router
codex-router --version
codex-router demo
```

The offline demo needs no API key or Git project. If you already have another installation, [review the switching instructions](https://github.com/zpresende/codex-router/blob/main/docs/reference.md#homebrew) first.

## Enable routing

In your Git project, run `codex-router setup`, then `codex-router verify`. Setup creates a hook shortcut that follows Homebrew upgrades. Live routing uses your ChatGPT plan and a separately billed OpenAI Decisions API key. [Read the quick start](https://github.com/zpresende/codex-router#start) before sending a prompt.

## Update

```sh
brew update
brew upgrade codex-router
```

## Uninstall

If you only tried the demo, run `brew uninstall codex-router`. If you enabled routing or created the hook shortcut, [disable routing and remove the shortcut](https://github.com/zpresende/codex-router/blob/main/docs/reference.md#uninstall-the-cli) before uninstalling the formula.

[Releases](https://github.com/zpresende/codex-router/releases) · [Report an issue](https://github.com/zpresende/codex-router/issues) · [MIT license](LICENSE)
