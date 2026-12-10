# darkmode

A minimal `bash`-only coding-agent harness forked from [microsoft/FreeHand](https://github.com/microsoft/FreeHand), upgraded with multi-provider switching in CLI & Web UI, `--system-prompt` from file, an interactive Web folder picker, clean text branding, and DeepSeek streaming fixes.

## Install

On macOS (Apple Silicon / Intel) or Linux (x64 / arm64):

```bash
curl -LsSf https://raw.githubusercontent.com/spflw/darkmode/main/install.sh | sh
```

The installer downloads the standalone binary from [GitHub Releases](https://github.com/spflw/darkmode/releases) into `~/.local/bin/darkmode` and verifies its SHA256 checksum. No Python or dependencies required.

You can also download binaries directly from [Releases](https://github.com/spflw/darkmode/releases):
- `darkmode-macos-arm64` (Apple Silicon)
- `darkmode-macos-x64` (Intel Mac)
- `darkmode-linux-x64`
- `darkmode-linux-arm64`

## Quick start

```bash
darkmode login                              # Sign in (ChatGPT / OpenAI / Anthropic / DeepSeek / OpenRouter / etc.)
cd your/project
darkmode                                    # Interactive CLI
darkmode web                                # Browser UI
darkmode -p "fix the failing test"          # Headless mode
darkmode --system-prompt ./prompt.md        # Custom system prompt from file
darkmode --system-prompt ./prompt.md web    # Custom system prompt in Browser UI
```

## Features

- **Minimal FreeHand runtime**: ~200-word runtime description, single `bash` tool with model-set timeouts, self-managed `transcript.json`, and turn meter.
- **Multi-provider switching everywhere**: switch models across all configured providers/connections in CLI (`/model`, with provider labels shown on every model, banner, and footer) and inside active Web UI sessions (automatic transcript conversion across OpenAI Responses, Anthropic Messages, and Chat Completions).
- **Custom system prompt from file**: `--system-prompt path/to/prompt.md` works in CLI, `-p`, `web`, and `acp`.
- **Web UI folder picker**: browse directories or open the native OS folder dialog (`Choose in Finder…` / `zenity` / `kdialog`), with proper handling of spaces in paths.
- **Minimal Web UI**: no splash animations; clean text branding (`darkmode`).
- **DeepSeek / OpenAI-compatible streaming fix**: deduplicates repeated `function.name` chunks in SSE streams.

## Build from source

```bash
git clone https://github.com/spflw/darkmode.git && cd darkmode
uv sync --extra dev
uv run darkmode
```

## License

MIT — forked from [microsoft/FreeHand](https://github.com/microsoft/FreeHand). See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
