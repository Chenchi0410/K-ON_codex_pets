# 『けいおん！』Codex ピクセルペット

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

Codex デスクトップアプリ向けに制作した、『けいおん！』（K-ON!）メインキャラクターの非公式ピクセルペットです。

## 利用可能なペット

| キャラクター | パッケージ | 状態 |
| --- | --- | --- |
| 平沢 唯 | [`pets/yui-hirasawa`](pets/yui-hirasawa) | 完成 |
| 琴吹 紬 | [`pets/tsumugi-kotobuki`](pets/tsumugi-kotobuki) | 完成 |
| 田井中 律 | [`pets/ritsu-tainaka`](pets/ritsu-tainaka) | 完成 |
| 秋山 澪 | — | 制作予定 |
| 中野 梓 | — | 制作予定 |

完成済みの各パッケージには、`pet.json` と透過対応の `spritesheet.webp` が含まれ、Codex の9種類のアニメーション状態に対応しています。

## プレビュー

### 平沢 唯

![平沢唯アニメーションシート](previews/yui-hirasawa.png)

### 琴吹 紬

![琴吹紬アニメーションシート](previews/tsumugi-kotobuki.png)

### 田井中 律

![田井中律アニメーションシート](previews/ritsu-tainaka.png)

## インストール

このリポジトリをクローンまたはダウンロードし、使用したいペットのフォルダーを Codex のペットディレクトリにコピーします。

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\pets" | Out-Null
Copy-Item -Recurse .\pets\yui-hirasawa "$HOME\.codex\pets\"
```

macOS / Linux：

```bash
mkdir -p ~/.codex/pets
cp -R pets/yui-hirasawa ~/.codex/pets/
```

`yui-hirasawa` は別のパッケージ名に置き換えられます。`pets/` 内の全フォルダーをコピーしても構いません。更新した画像がキャッシュされている場合は、Codex を再起動するか、別のペットに切り替えてから戻してください。

## パッケージ構成

```text
pets/<pet-id>/
├── pet.json
└── spritesheet.webp
```

スプライトシートは 192×208 ピクセルのセルを 8×9 に配置しています。9行は、待機、右移動、左移動、手を振る、ジャンプ、失敗、入力待ち、作業中、レビューの順です。

## 免責事項

本リポジトリは非営利のファンプロジェクトです。『けいおん！』および登場キャラクターに関する権利は、それぞれの権利者に帰属します。本プロジェクトは、かきふらい、芳文社、京都アニメーション、TBS、その他の権利者とは提携・承認・公式関係にありません。詳細は [NOTICE.md](NOTICE.md) をご覧ください。

