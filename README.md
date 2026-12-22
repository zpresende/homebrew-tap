# Homebrew tap for Codex Router

Install [Codex Router](https://github.com/zpresende/codex-router) on macOS with Homebrew. The [formula](Formula/codex-router.rb) downloads the Apple Silicon or Intel binary from a tagged GitHub release and checks its SHA-256 digest.

## Install

If you already have Codex Router, [update your Homebrew installation](#update) or [review how to switch to Homebrew](https://github.com/zpresende/codex-router/blob/main/docs/reference.md#homebrew) first.

```sh
brew install zpresende/tap/codex-router
codex-router --version
```

Try `codex-router demo` offline without an API key or Git project. You can also [install without Homebrew](https://github.com/zpresende/codex-router/blob/main/docs/reference.md#precompiled-macos-installer).

## Enable routing

Run `codex-router setup` in your Git project, even if a teammate already enabled Team routing. Setup creates a hook shortcut that follows Homebrew upgrades. Once routing is enabled, run `codex-router verify`.

Live routing uses your ChatGPT plan and a separately billed OpenAI Decisions API key. [Read the quick start](https://github.com/zpresende/codex-router#start) before sending a prompt.

## Update

Check for updates with `brew outdated codex-router`. To install the latest version, run `brew upgrade codex-router`.

## Uninstall

If you only tried the demo, run `brew uninstall codex-router`. If you enabled routing or created a hook shortcut, follow the [uninstall guide](https://github.com/zpresende/codex-router/blob/main/docs/reference.md#uninstall-the-cli) to disable routing in every checkout and remove the shortcut before running `brew uninstall codex-router`.

[Releases](https://github.com/zpresende/codex-router/releases) · [Report an issue](https://github.com/zpresende/codex-router/issues) · [MIT license](LICENSE)
