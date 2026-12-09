# Poly for VS Code ⚡

[![CI](https://github.com/RitualDev-Lab/vscode-poly/actions/workflows/ci.yml/badge.svg)](https://github.com/RitualDev-Lab/vscode-poly/actions)
[![Visual Studio Marketplace Version](https://img.shields.io/badge/VS%20Code-v0.6.2-blue.svg)](https://marketplace.visualstudio.com)
[![Open VSX Version](https://img.shields.io/badge/Open%20VSX-v0.6.2-purple.svg)](https://open-vsx.org/extension/ritualdev-lab/vscode-poly)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Powered by Poly](https://img.shields.io/badge/CLI-Poly%20v0.6.2-38bdf8.svg)](https://github.com/RitualDev-Lab/poly)

The official **Visual Studio Code extension** for **[Poly](https://github.com/RitualDev-Lab/poly)** — The Universal Polyglot CLI Package & Dependency Orchestrator for Node.js, Python, Rust, and Go.

![Poly VS Code Extension Demo](media/demo.gif)

## ⚖️ Comparison: Hard Benchmarks & Before vs After

| Monorepo IDE Task | Switching Between `npm`, `pip`, `cargo`, `go` | With `Poly for VS Code` | Productivity Gain |
| :--- | :---: | :---: | :---: |
| **Add cross-language dependencies** | 4 different CLIs & syntaxes | **1 PURL picker (`npm:`, `pypi:`, `cargo:`, `go:`)** | **Zero terminal context switches** |
| **Drift & OSV vulnerability check** | Manual audit per language | **Sidebar health monitor + `poly.audit` / `poly.fix`** | **Unified lock integrity & fixes** |
| **Toolchain & compiler debugging** | Guessing missing `uv` / `rustc` / `gcc` | **Hover manifests + 1-click `poly.doctor`** | **Instant environment diagnosis** |


---

## 🚀 Quickstart

- **Supported Editors & Runtimes:** VS Code `^1.85+`, Cursor, and Windsurf on Linux, macOS, and Windows (`Node.js >= 20` / Poly CLI).
- **Install Extension vs Zero-Install CLI:**

```bash
# Install extension (Open VSX / VS Code Marketplace) & run workspace diagnostics:
code --install-extension ritualdev-lab.vscode-poly
npx -y @ritualdev-lab/poly doctor
# Expected output: ✓ Poly v0.7.2 | Detected ecosystems: node, python | OSV & poly.lock ready
```

**Minimal Config (`poly.toml` or VS Code `settings.json`):** `ecosystems = ["npm", "pypi"]` / `"poly.auditOnSave": true`.

1. Install `ritualdev-lab.vscode-poly` from Open VSX or VS Code Marketplace.
2. Open any folder containing `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, or `poly.toml`.
3. Click the **Poly** Activity Bar icon to inspect dependencies, run `Poly: Audit Security Vulnerabilities (OSV)`, or `Poly: Add Dependency (PURL)`.

## Features

- **Activity Bar Poly Explorer**:
  - **Workspace Members & Dependencies Tree**: Inspect monorepo components across all ecosystems with real-time dependency status and versions.
  - **System Health & Toolchains View**: Live diagnosis of Node, Python, Astral uv, Rust, Go, native C/C++ compilers, and registry latencies.
- **PURL Dependency Installer**: Add dependencies with shorthand prefixes (`npm:zod`, `pypi:fastapi`, `cargo:tokio`, `go:github.com/gin-gonic/gin`) from the command palette or sidebar.
- **Interactive Terminal Integration**: Execute `poly install`, `poly audit`, `poly fix`, `poly doctor`, and `poly docker` inside a dedicated, colorized Poly terminal.
- **Manifest Hover Provider**: Hover over package names in `package.json`, `pyproject.toml`, `Cargo.toml`, or `go.mod` to see resolved versions, licenses, and `poly.lock` verification status.
- **Status Bar Health Monitor**: One-click status indicator showing workspace determinism, drift status, and quick links to run diagnostics.

---

## Commands Contributed

| Command | Title | Description |
| :--- | :--- | :--- |
| `poly.addDependency` | **Poly: Add Dependency (PURL)** | Add a package using universal shorthand syntax |
| `poly.install` | **Poly: Install & Sync Dependencies** | Reconcile dependencies across all monorepo members |
| `poly.audit` | **Poly: Audit Security Vulnerabilities** | Scan workspace against OSV database |
| `poly.fix` | **Poly: Auto-Heal Vulnerabilities** | Auto-patch manifests and regenerate `poly.lock` |
| `poly.doctor` | **Poly: Run System Diagnostics** | Comprehensive toolchain, compiler, and network audit |
| `poly.docker` | **Poly: Generate Multi-Stage Dockerfile** | Generate multi-stage Docker & DevContainer files |
| `poly.verifyLock` | **Poly: Verify poly.lock Cryptographic Integrity** | Verify SHA-256 composite lockfile determinism |
| `poly.dev` | **Poly: Run Parallel Dev Matrix** | Launch concurrent multi-service process runner |
| `poly.outdated` | **Poly: Check Outdated Dependencies** | Cross-ecosystem semver upgrade intelligence |
| `poly.agentAdd` | **Poly: Add Dependency with AI Sandboxing** | Safe dependency installation with script sandboxing |
| `poly.refresh` | **Poly: Refresh Workspace** | Re-scan workspace members and health report |

---

## Keyboard Shortcuts & Editor Context Actions

Right-click inside `poly.toml`, `package.json`, `pyproject.toml`, `Cargo.toml`, or `go.mod` to run **Audit Security Vulnerabilities (OSV)**, **Install & Sync Dependencies**, or **Verify `poly.lock` Integrity** directly:

| Action | Windows / Linux | macOS |
|---|---|---|
| Audit Security Vulnerabilities (OSV) | `Ctrl+Alt+P A` | `Cmd+Alt+P A` |
| Auto-Heal Vulnerabilities (`poly fix`) | `Ctrl+Alt+P F` | `Cmd+Alt+P F` |
| Verify `poly.lock` Integrity | `Ctrl+Alt+P V` | `Cmd+Alt+P V` |
| Install & Sync Dependencies | `Ctrl+Alt+P I` | `Cmd+Alt+P I` |

## ⚙️ Configuration & Extension Settings

This extension contributes the following settings:

* `poly.executablePath`: Path to the `poly` CLI binary (defaults to `poly`).
* `poly.enableHover`: Enable rich dependency metadata on hover in manifest files (defaults to `true`).
* `poly.autoCheckDrift`: Automatically verify lockfile cryptographic integrity when manifests change (defaults to `true`).

---

## Requirements

Ensure that `@ritualdev-lab/poly` is installed globally:

```bash
npm install -g @ritualdev-lab/poly
```

---

## Related Repositories

- **Core CLI**: [RitualDev-Lab/poly](https://github.com/RitualDev-Lab/poly)
- **Official GitHub Action**: [RitualDev-Lab/setup-poly](https://github.com/RitualDev-Lab/setup-poly)
- **Web Platform & Docs**: [RitualDev-Lab/poly-web](https://github.com/RitualDev-Lab/poly-web)

---

## License

MIT © [RitualDev Lab](https://ritualdev.in)

---

---

## 💖 Sponsor & Support

If you find this project valuable, consider supporting our open-source development:

[![Sponsor on Dodo Payments](https://img.shields.io/badge/Sponsor_via_Dodo-Payments-8b5cf6?style=for-the-badge&logo=shield&logoColor=white)](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
[![Interactive Donation Portal](https://img.shields.io/badge/Donation_Portal-Cards%20%7C%20UPI%20%7C%20Apple%20Pay-ff5964?style=for-the-badge&logo=heart&logoColor=white)](https://ritualdev.in/donate)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-RitualDev--Lab-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/RitualDev-Lab)

- [**⚡ 1-Click Dodo Payments Checkout**](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
- [**🎁 Interactive Donation Portal**](https://ritualdev.in/donate)
- [**❤️ GitHub Sponsors**](https://github.com/sponsors/RitualDev-Lab)

---

## 🛡️ Community & Governance
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Accessibility Statement](ACCESSIBILITY.md)
- [License](LICENSE)
