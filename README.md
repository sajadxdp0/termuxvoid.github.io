<p align="center">
  <img src="assets/logo.png" alt="TermuxVoid" width="100">
</p>

<h1 align="center">TermuxVoid Website</h1>

<p align="center">
  Documentation-style site for TermuxVoid, an independently maintained community ecosystem for people learning Android and Linux with Termux — projects, security tools, Android tooling, builds, AI tools, and terminal customization, available as both APT (dpkg) and Pacman repositories.
</p>

<p align="center">
  <a href="https://termuxvoid.github.io"><img src="https://img.shields.io/badge/Site-Live-0969da?style=for-the-badge&logo=googlechrome&logoColor=000" alt="Live Site"></a>
  <a href="https://github.com/TermuxVoid/repo/stargazers"><img src="https://img.shields.io/github/stars/TermuxVoid/repo?style=for-the-badge&logo=github&color=0969da&labelColor=0a0a0a" alt="Stars"></a>
  <a href="https://github.com/TermuxVoid/repo/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-BSD_3--Clause-0969da?style=for-the-badge&logo=opensourceinitiative&logoColor=000" alt="License"></a>
  <a href="https://t.me/termuxvoid"><img src="https://img.shields.io/badge/Telegram-Join-0969da?style=for-the-badge&logo=telegram&logoColor=000" alt="Telegram"></a>
</p>

---

## Overview

A documentation-style site built with vanilla HTML, CSS, and JavaScript: projects, a live package index, install commands, packaging notes, and community links. The registry reads package metadata directly from the TermuxVoid repository, so the tool list, counts, versions, and dependencies are never hard-coded. TermuxVoid publishes the same package set to both an APT (dpkg) and a Pacman repository.

The interface uses a light/dark theme with a dark masthead, bordered cards, system sans and monospace fonts, blue links, filter pills, and a vertical package list with package metadata. It follows the system light/dark preference unless the visitor explicitly switches themes. No framework, no build step.

## Features

| Feature | Description |
|---|---|
| **Live Registry** | Every tool, count, version, and dependency is fetched from the remote `Packages` index |
| **Interface** | Light/dark theme, bordered cards, filter pills, and a sticky page sidebar |
| **Projects** | Real TermuxVoid projects: APT and Pacman repositories, tvpkg, apkgen-cli, Flutter, TTT, MorphShell, themes, and fonts |
| **Category Filters** | Filter by recon, network, tunnels, web, exploitation, passwords, AI, Android, crypto, OSINT, utilities, development, and other |
| **Tool Icons** | SVG and PNG icons live in `assets/icons/`; a default icon is shown automatically when a package has no icon yet |
| **Package List** | Full-width repository-style rows with icon, version, description, category, install command, and record link |
| **Search** | Search names, descriptions, sections, and categories; press `/` to focus and `Esc` to dismiss |
| **Index Preview** | The index shows the first 10 records; one click reveals the full catalog |
| **Copy to Clipboard** | One-tap copy for repository setup commands and install commands |
| **Packaging Notes** | The "How it works" section documents package scripts, checksums, signed metadata, catalogs, runtime, and tvpkg |
| **README-Synced FAQ** | Registry notes mirror the repository README instead of making separate promises |
| **Theme Switch** | Follows the system light/dark preference by default; an explicit choice persists in `localStorage` |
| **Responsive** | Mobile navigation and stacked package record layout |
| **Zero Dependencies** | Pure HTML/CSS/JS — no bundler, no framework, no npm |

## Project Structure

```
.
├── index.html             # Main page (overview, projects, package index, install, notes, community)
├── tool.html              # Package detail page
├── assets/
│   ├── logo.png           # Site logo
│   ├── favicon.png        # Favicon
│   └── icons/             # Tool icons (SVG/PNG), category icons, manifest.js, default.svg
├── css/
│   └── style.css          # Tokens, layout, components, responsive rules
├── tools/
│   └── icons-manifest.js  # Regenerates assets/icons/manifest.js
└── js/
    ├── packages.js        # Debian Packages parser and cached fetch (IIFE)
    ├── common.js          # Shared escape, URL, icon, copy, menu, scroll helpers
    ├── app.js             # Package index rendering, filters, search, stats, scroll chrome
    └── theme.js           # Early theme apply, system preference, light/dark toggle
```

## Adding a Tool Icon

Icons are looked up by package name through `assets/icons/manifest.js`:

1. Add `assets/icons/<package-name>.svg` or `assets/icons/<package-name>.png`.
2. Run `node tools/icons-manifest.js`.
3. Commit the icon and the regenerated `manifest.js`.

For example, `sqlmap` uses `assets/icons/sqlmap.svg`. If a package has no icon, the page falls back to `assets/icons/default.svg`. Category icons use the `cat-` prefix and are left out of the manifest automatically.

## Getting Started

Clone and open locally:

```bash
git clone https://github.com/TermuxVoid/termuxvoid.github.io.git
cd termuxvoid.github.io
# Open index.html in any browser — no server required
```

Or visit the live site: **[termuxvoid.github.io](https://termuxvoid.github.io)**

## Adding the Repository (Termux)

TermuxVoid publishes the same package set to both an APT and a Pacman repository. Add the one matching your setup:

**APT (dpkg) Termux**

```bash
curl -fsSL https://v.gd/termuxvoid_apt | bash
```

**Pacman Termux**

```bash
curl -fsSL https://v.gd/termuxvoid_pacman | bash
```

If a short link fails to resolve, enable Private DNS on Android (for example `dns.google`) or use the direct commands from the [TermuxVoid org profile README](https://github.com/termuxvoid).

Once added, install any tool with the command for your setup:

```bash
pkg install <tool-name>    # APT bootstrap
pacman -S <tool-name>      # Pacman bootstrap
```

## Tech Stack

- **HTML5** — semantic markup
- **CSS3** — custom properties, responsive grid, reduced-motion support
- **Vanilla JS** — IIFE modules, `fetch` API, `Clipboard` API
- **System fonts** — system sans stack for prose, native monospace for code and package data
- **Icons** — project logos from upstream repositories and websites, Simple Icons brand marks (CC0), custom SVG/PNG icons, and a default fallback

## Contributing

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/my-change`)
3. Commit your changes (`git commit -m "Add my change"`)
4. Push to the branch (`git push origin feature/my-change`)
5. Open a Pull Request

## Community

- **Telegram:** [@termuxvoid](https://t.me/termuxvoid)
- **YouTube:** [@alienkrishnorg](https://youtube.com/@alienkrishnorg)
- **Issues:** [GitHub Issues](https://github.com/TermuxVoid/repo/issues)
- **Email:** [termuxvoid@gmail.com](mailto:termuxvoid@gmail.com)

## Credits

Some tool icons come from upstream projects. Some brand marks are from [Simple Icons](https://simpleicons.org/) (CC0 1.0). Other logos belong to their respective projects and are used for identification. Remaining icons are custom assets made for this site. Trademarks remain with their owners.

## License

This project is licensed under the [BSD 3-Clause License](https://github.com/TermuxVoid/repo/blob/main/LICENSE).

---

<p align="center">
  Built for the security research community.
</p>
