# darkmode

Fork of [microsoft/FreeHand](https://github.com/microsoft/FreeHand).

Keeps the minimal `bash`-only runtime, and adds multi-provider model switching in CLI and Web UI, `--system-prompt`, a folder picker in the Web UI, no splash screen, and a fix for DeepSeek tool-call streaming.

## Install

macOS (`arm64` / `x64`) and Linux (`x64` / `arm64`):

```sh
curl -LsSf https://raw.githubusercontent.com/spflw/darkmode/main/install.sh | sh
```

Or grab a binary from [Releases](https://github.com/spflw/darkmode/releases).

## Usage

```sh
darkmode login
darkmode
darkmode web
darkmode -p "fix the failing test"
darkmode --system-prompt ./prompt.md
darkmode --system-prompt ./prompt.md web
```

## Build from source

```sh
git clone https://github.com/spflw/darkmode.git
cd darkmode
uv sync --extra dev
uv run darkmode
```

## License

MIT ([LICENSE](LICENSE), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
