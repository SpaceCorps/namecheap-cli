# Namecheap CLI: domains and DNS records from your terminal

[![Namecheap CLI: domains and DNS records from your terminal](docs/og-image.png)](https://spacecorps.github.io/namecheap-cli/)

[![CI](https://github.com/SpaceCorps/namecheap-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/SpaceCorps/namecheap-cli/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-online-success)](https://spacecorps.github.io/namecheap-cli/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Namecheap CLI** (`namecheap-cli`) is a command-line client for the [Namecheap](https://www.namecheap.com/) API. Check domain availability, list your domains, manage DNS records and switch nameservers from a shell or a script, with JSON output when you need it. Written in Rust.

[Install](#installation) · [Authentication](#setup--authentication) · [Commands](#usage) · [Documentation](https://spacecorps.github.io/namecheap-cli/) · [AI agent guide](https://spacecorps.github.io/namecheap-cli/llms.txt)

## Features

- **Domain Availability**: Check availability and premium pricing for multiple domains simultaneously.
- **Domain Management**: List all registered domains in your account, filter by search term, sort, and inspect domain details (status, expiration, nameservers, WhoisGuard).
- **DNS Records Management**:
  - List host records (A, AAAA, CNAME, TXT, MX, etc.).
  - Add and delete DNS host records.
  - Switch between Namecheap BasicDNS and custom nameservers.
- **Credential & Config Management**: Save credentials in a local config file (`namecheap/config.json` in your user config directory, plain JSON) or supply them through environment variables or CLI flags.
- **IP Detection Utility**: Quick helper command (`namecheap-cli ip`) to detect your public IP address for Namecheap API IP whitelisting.
- **Scripting & Automation Ready**: Output any command formatted as structured JSON with `--json`.

## Installation

You need [Rust](https://www.rust-lang.org/tools/install). Install straight from GitHub:

```bash
cargo install --git https://github.com/SpaceCorps/namecheap-cli
```

Or build from a clone; the binary ends up at `target/release/namecheap-cli`:

```bash
git clone https://github.com/SpaceCorps/namecheap-cli.git
cd namecheap-cli
cargo build --release
```

## Setup & Authentication

Namecheap API requires three credentials:
1. **API Username**
2. **API Key** (generated under Namecheap Profile -> Tools -> Business & Dev Tools -> Namecheap API Access)
3. **Whitelisted Client IP** (Namecheap enforces IP whitelisting)

### 1. Check your public IP
```bash
namecheap-cli ip
```
Add this IP to your Namecheap Whitelisted IPs in the dashboard.

### 2. Configure credentials
Save credentials once:
```bash
namecheap-cli config set --api-user <YOUR_USER> --api-key <YOUR_KEY> --client-ip <YOUR_IP>
```
Or use environment variables:
```bash
export NAMECHEAP_API_USER="your-username"
export NAMECHEAP_API_KEY="your-api-key"
export NAMECHEAP_CLIENT_IP="your-public-ip"
export NAMECHEAP_SANDBOX="false"
```

To view current settings:
```bash
namecheap-cli config show
```

## Usage

### Domain Availability Check
```bash
# Check availability of one or more domains
namecheap-cli domains check example.com mycoolapp.io rustacean.dev

# JSON output
namecheap-cli domains check example.com --json
```

### List Registered Domains
```bash
# List domains
namecheap-cli domains list

# Filter and paginate
namecheap-cli domains list --search "myproject" --page 1 --page-size 50
```

### Domain Details
```bash
namecheap-cli domains info example.com
```

### DNS Records
```bash
# List DNS host records
namecheap-cli dns list example.com

# Add an A record
namecheap-cli dns add example.com --name "@" --record-type "A" --address "192.0.2.1" --ttl 1800

# Add a CNAME record
namecheap-cli dns add example.com --name "www" --record-type "CNAME" --address "example.com."

# Delete a record
namecheap-cli dns delete example.com --name "www" --record-type "CNAME"

# Point to custom nameservers (Cloudflare, Route53, etc.)
namecheap-cli dns set-custom example.com --nameservers "ns1.example.com,ns2.example.com"

# Reset to Namecheap default DNS
namecheap-cli dns set-default example.com
```

### Using Sandbox
To test commands against the Namecheap Sandbox API, pass the `--sandbox` flag or set `--sandbox true` in `config set`:
```bash
namecheap-cli --sandbox domains check sandbox-test-123.com
```

## More SpaceCorps tools

| Tool | What it does |
|:---|:---|
| [Cloudflare CLI](https://github.com/SpaceCorps/Cloudflare-Cli) | DNS, zones, page rules and cache purge on the Cloudflare v4 API. |
| [Spaceship CLI](https://github.com/SpaceCorps/Spaceship-Cli) | Domains, DNS and hosting at the Spaceship registrar. |
| [Loopia CLI](https://github.com/SpaceCorps/Loopia-Cli) | Domains, subdomains, DNS records and billing over Loopia's XML-RPC API. |
| [Sliplane CLI](https://github.com/SpaceCorps/Sliplane-Cli) | Deploy and manage services on Sliplane cloud hosting. |

See [all SpaceCorps repositories](https://github.com/SpaceCorps). Built by [SpaceCorps](https://spacecorps.tech), the team behind the [Space3d](https://github.com/SpaceCorps/Space3d) game engine and the space MMO [SpaceCorps 2027](https://play.spacecorps.tech/).

## License

MIT License. See [LICENSE](LICENSE) for details.
