# darkmode

A minimal `bash`-only coding-agent harness forked from [microsoft/FreeHand](https://github.com/microsoft/FreeHand), enhanced with multi-provider switching in both CLI and Web UI, `--system-prompt`, an interactive Web folder picker, clean text branding, and DeepSeek streaming fixes.

## Features

- **Pure FreeHand minimal runtime**: ~200-word runtime prompt, single `bash` tool with model-set timeouts, full model control over `transcript.json`, and turn meter.
- **Multi-provider switching everywhere**:
  - Switch between models across all configured providers/connections in CLI (`/model`, with provider labels shown on every model, banner, and footer) and inside active Web UI sessions (automatic transcript conversion across Responses, Anthropic Messages, and Chat Completions).
- **Custom system prompt from file**:
  - `--system-prompt path/to/prompt.md` works in CLI, `-p`, `web`, and `acp`.
- **Web UI folder picker**: interactive folder browser + native OS picker (`Choose in Finder…` / `zenity` / `kdialog`) with full support for spaces in paths.
- **Minimal web UI**: no splash/welcome animations; sidebar displays clean text branding (`darkmode`).
- **DeepSeek / OpenAI-compatible streaming fix**: deduplicates repeated `function.name` chunks in `openai-chat` SSE streams.

## Download Binary (macOS & Linux)

Prebuilt standalone single-file binaries are published on [GitHub Releases](https://github.com/spflw/darkmode/releases) for:
- `darkmode-macos-arm64` (Apple Silicon)
- `darkmode-macos-x64` (Intel Mac)
- `darkmode-linux-x64`
- `darkmode-linux-arm64`

Example install (macOS Apple Silicon):

```bash
curl -LsSf https://github.com/spflw/darkmode/releases/latest/download/darkmode-macos-arm64 -o ~/.local/bin/darkmode
chmod +x ~/.local/bin/darkmode
```

On macOS, if Gatekeeper warns on first run: `xattr -d com.apple.quarantine ~/.local/bin/darkmode`.

## Usage

```bash
darkmode login                              # Sign in or add API keys
darkmode                                    # Interactive CLI in current directory
darkmode web                                # Browser interface
darkmode -p "fix the failing test"          # Headless mode
darkmode --system-prompt ./prompt.md        # Custom system prompt from .md file
darkmode --system-prompt ./prompt.md web    # Custom system prompt in Web UI
```

## Build from Source

```bash
git clone https://github.com/spflw/darkmode.git && cd darkmode
uv sync --extra dev
uv run darkmode
```

## License

MIT — based on [microsoft/FreeHand](https://github.com/microsoft/FreeHand). See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
