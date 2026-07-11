# K-ON! Codex Pets

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

Fan-made animated pixel pets inspired by the main cast of *K-ON!* for the Codex desktop app.

## Available pets

| Character | Package | Status |
| --- | --- | --- |
| Yui Hirasawa | [`pets/yui-hirasawa`](pets/yui-hirasawa) | Available |
| Tsumugi Kotobuki | [`pets/tsumugi-kotobuki`](pets/tsumugi-kotobuki) | Available |
| Ritsu Tainaka | [`pets/ritsu-tainaka`](pets/ritsu-tainaka) | Available |
| Mio Akiyama | — | Planned |
| Azusa Nakano | — | Planned |

Each available package contains `pet.json` and a transparent `spritesheet.webp` with nine Codex animation states.

## Previews

### Yui Hirasawa

![Yui Hirasawa animation sheet](previews/yui-hirasawa.png)

### Tsumugi Kotobuki

![Tsumugi Kotobuki animation sheet](previews/tsumugi-kotobuki.png)

### Ritsu Tainaka

![Ritsu Tainaka animation sheet](previews/ritsu-tainaka.png)

## Installation

Clone or download this repository, then copy the desired pet folder into your Codex pets directory.

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\pets" | Out-Null
Copy-Item -Recurse .\pets\yui-hirasawa "$HOME\.codex\pets\"
```

macOS or Linux:

```bash
mkdir -p ~/.codex/pets
cp -R pets/yui-hirasawa ~/.codex/pets/
```

Replace `yui-hirasawa` with another package name, or copy every folder under `pets/`. Restart Codex, or switch to another pet and back, if an updated sprite remains cached.

## Package structure

```text
pets/<pet-id>/
├── pet.json
└── spritesheet.webp
```

The spritesheets use 192×208 pixel cells arranged in an 8×9 atlas. The nine rows are: idle, running right, running left, waving, jumping, failed, waiting, working, and review.

## Disclaimer

This is a non-commercial fan project. *K-ON!* and its characters belong to their respective rights holders. The repository is not affiliated with or endorsed by Kakifly, Houbunsha, Kyoto Animation, TBS, or other rights holders. See [NOTICE.md](NOTICE.md).

