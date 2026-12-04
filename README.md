# unnatx-labs Flatpak Repository

Official [Flatpak](https://flatpak.org) repository for Linux desktop applications published by **[unnatx-labs](https://github.com/unnatx-labs)**, automatically built from GitHub Releases and hosted on GitHub Pages.

[![Publish Flatpak Repository](https://github.com/unnatx-labs/flatpak-repo/actions/workflows/publish-flatpak.yml/badge.svg)](https://github.com/unnatx-labs/flatpak-repo/actions/workflows/publish-flatpak.yml)

---

## Quick Start (Any Linux Distribution)

Add the `unnatx-labs` Flatpak remote and install **YTD4j**:

```bash
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --if-not-exists --user unnatx-labs https://unnatx-labs.github.io/flatpak-repo/unnatx-labs.flatpakrepo
flatpak install --user unnatx-labs io.github.unnatx_labs.YTD4j
flatpak run io.github.unnatx_labs.YTD4j
```

Update anytime with standard `flatpak`:

```bash
flatpak update --user io.github.unnatx_labs.YTD4j
```

Or install directly from the standalone `.flatpak` bundle:

```bash
flatpak install --user https://unnatx-labs.github.io/flatpak-repo/YTD4j.flatpak
```

---

## Available Apps

| App ID | Name | Source |
| --- | --- | --- |
| `io.github.unnatx_labs.YTD4j` | **YTD4j** | [unnatx-labs/YTD4j](https://github.com/unnatx-labs/YTD4j) |

## License

[MIT License](LICENSE) © 2026 [unnatx-labs](https://github.com/unnatx-labs).
