# 《轻音少女》Codex 像素宠物

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

为 Codex 桌面应用制作的《轻音少女》（K-ON!）主角团同人像素宠物。

## 可用宠物

| 角色 | 宠物包 | 状态 |
| --- | --- | --- |
| 平泽唯 | [`pets/yui-hirasawa`](pets/yui-hirasawa) | 已完成 |
| 琴吹䌷 | [`pets/tsumugi-kotobuki`](pets/tsumugi-kotobuki) | 已完成 |
| 田井中律 | [`pets/ritsu-tainaka`](pets/ritsu-tainaka) | 已完成 |
| 秋山澪 | — | 计划制作 |
| 中野梓 | — | 计划制作 |

每个已完成的宠物包都包含 `pet.json` 和带透明通道的 `spritesheet.webp`，覆盖九种 Codex 动画状态。

## 预览

### 平泽唯

![平泽唯动画图集](previews/yui-hirasawa.png)

### 琴吹䌷

![琴吹䌷动画图集](previews/tsumugi-kotobuki.png)

### 田井中律

![田井中律动画图集](previews/ritsu-tainaka.png)

## 安装方法

克隆或下载本仓库，然后把需要的宠物文件夹复制到 Codex 宠物目录。

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\pets" | Out-Null
Copy-Item -Recurse .\pets\yui-hirasawa "$HOME\.codex\pets\"
```

macOS 或 Linux：

```bash
mkdir -p ~/.codex/pets
cp -R pets/yui-hirasawa ~/.codex/pets/
```

可以把 `yui-hirasawa` 替换成其他宠物包名称，也可以复制 `pets/` 下的全部文件夹。如果更新后的图像仍被缓存，请重启 Codex，或先切换到其他宠物再切回来。

## 文件结构

```text
pets/<pet-id>/
├── pet.json
└── spritesheet.webp
```

精灵图以 192×208 像素为单格，组成 8×9 图集。九行依次为：静止、向右移动、向左移动、挥手、跳跃、失败、等待、工作中和检查。

## 免责声明

本仓库是非商业同人项目。《轻音少女》及其角色的相关权利归各权利人所有。本项目与 kakifly、芳文社、京都动画、TBS 及其他权利人不存在隶属、授权或背书关系。详见 [NOTICE.md](NOTICE.md)。

