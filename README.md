# Clash Config Examples

Ready-to-use configuration templates for Clash / ClashX / Clash Meta / Clash Verge.

## Templates

| Template | Description | Use Case |
|----------|-------------|----------|
| [basic.yaml](templates/basic.yaml) | Minimal working config | Getting started |
| [streaming.yaml](templates/streaming.yaml) | Netflix / Disney+ / YouTube split routing | Streaming media |
| [gaming.yaml](templates/gaming.yaml) | Low-latency routing for Steam / Epic / Riot | Gaming |
| [developer.yaml](templates/developer.yaml) | GitHub / NPM / Docker / PyPI routing + DNS | Development workflow |
| [privacy.yaml](templates/privacy.yaml) | All traffic proxied + DoH + TUN mode | Maximum privacy |

## Quick Start

1. Download the template that fits your scenario
2. Replace `server`, `password`, `uuid` with your own proxy credentials
3. Import into your Clash client

**Need proxy credentials?** You'll need a subscription from a proxy service provider.

## Usage

### ClashX (macOS)
Menu bar → Config → Import → select the `.yaml` file

### Clash Verge Rev (Windows/Mac/Linux)
Profiles → Import → paste file path or drag the file

### Clash Meta (CLI)
```bash
clash-meta -f path/to/config.yaml
```

## Validate Your Config

Paste your config into the **[Online Validator](https://clashx.tech/clash-config-validator)** to check for errors before importing.

## More Resources

- **[Full Template Library](https://clashx.tech/clash-config-templates)** — 6 scenario templates with one-click download
- **[YAML Configuration Guide](https://clashx.tech/clashx-config-yaml-guide)** — Understand every config field
- **[ClashX Tutorial](https://clashx.tech/tutorial)** — Step-by-step setup guide
- **[Client Comparison](https://clashx.tech/clash-clients-comparison)** — ClashX vs Clash Verge vs Stash

## Contributing

Found an issue or want to add a template? PRs welcome.

## License

MIT
