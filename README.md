# pi-openai-fast-mode

Pi package that adds a Fast Mode toggle for supported OpenAI API and Codex models.

<img style="width: 100%; height: auto;" alt="fast mode" src="https://raw.githubusercontent.com/johncmunson/pi-openai-fast-mode/refs/heads/main/preview-img.png" />

## Features

- Registers `/fast [on|off|toggle]`.
- Registers `--fast` to enable Fast Mode at startup.
- Injects `service_tier: "priority"` into matching OpenAI/OpenAI-Codex provider payloads.
- Shows a compact right-aligned TUI `fast` indicator only when enabled and the current model is configured.
- Persists state in user or project scope depending on how the package is loaded.

> View on the [Pi Package Registry](https://pi.dev/packages/pi-openai-fast-mode)

## Install

```bash
pi install npm:pi-openai-fast-mode
# or project-local
pi install -l npm:pi-openai-fast-mode
```

For local development:

```bash
pi -e ./src/index.ts
```

## Usage

```text
/fast          # toggle
/fast toggle   # toggle
/fast on       # enable
/fast off      # disable
```

Start Pi with Fast Mode enabled and persisted:

```bash
pi --fast
```

## Default configuration

Fast Mode starts disabled and only applies to exact provider/model pairs. The
`openai` allowlist follows the [API Fast pricing tables](https://developers.openai.com/api/docs/pricing?latest-pricing=fast);
the `openai-codex` allowlist follows the [Codex Speed guide](https://developers.openai.com/codex/speed).

The extension sends `service_tier: "priority"`, which the [API Fast mode guide](https://developers.openai.com/api/docs/guides/fast-mode)
documents as equivalent to `"fast"`. It never requests the separate Ultrafast tier.

On startup, the extension refreshes saved targets from the package defaults
without changing the saved on/off setting.

User-scoped state is stored under `~/.pi/agent/extensions/pi-openai-fast-mode/config.json`.
Project-scoped state is stored under `./.pi/pi-openai-fast-mode/config.json`.

## Development

```bash
npm install
npm run check
```
