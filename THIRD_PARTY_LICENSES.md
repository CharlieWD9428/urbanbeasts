# THIRD_PARTY_LICENSES — 第三方代码、素材与音乐登记

本文件逐条登记《都市猛兽 / Urban Beasts》使用的第三方资源。每引入一件新资源都要在这里追加一行，没登记就是没引入。

---

## 1. Godot Engine

- **类型**：游戏引擎（4.7.2 stable, mono）
- **来源**：<https://godotengine.org>
- **许可**：MIT License
- **版权**：Copyright (c) 2007-2026 Juan Linietsky, Ariel Manzur and contributors
- **义务**：随包保留 MIT 声明即可。引擎不并入本作源码的 GPL 授权（GPL 允许聚合分发，二者许可不冲突）。

## 2. Eric Matyas — 音乐与音效

- **类型**：全部背景音乐 + 部分音效
- **来源**：<https://soundimage.org>
- **作者**：Eric Matyas
- **许可**：CC BY 4.0 — <https://creativecommons.org/licenses/by/4.0/>
- **义务（发布页、游戏内致谢、本文件均须含）**：

  > Music and sound effects by Eric Matyas — www.soundimage.org

- **边界**：可商用、可剪辑改曲，**必须署名**。不署名即侵权。

## 3. Kenney — 瓦片与音效素材包

| 素材包 | 用途 | 许可 |
|---|---|---|
| Isometric Tiles City | 等距建筑体块占位 | CC0 1.0 |
| UI Audio | UI 开关/确认/页签音 | CC0 1.0 |
| Impact Sounds | 真材质脚步 | CC0 1.0 |
| Casino Audio | 发牌/洗牌/筹码 | CC0 1.0 |
| Kenney Pixel 字体（kenpixel.ttf） | 开场致谢标签 | CC0 1.0 |

- **来源**：<https://kenney.nl>
- **许可**：CC0 1.0 Universal（公共领域）— <https://creativecommons.org/publicdomain/zero/1.0/>
- **义务**：无（免署名、可商用）。仍在此登记以示来源。

## 4. Sonniss — GDC Game Audio Bundle 2026

- **类型**：拟真操作音效（13 件：研磨、萃取、打奶泡、出餐、切箱、刀划、纸张、信箱、倒酒、冰块等）
- **来源**：Sonniss 「GDC Game Audio Bundle 2026」随附授权文件
- **许可**：随包免版税授权——可商用、免署名、可用于游戏
- **注意**：**不得单独转售音频本体**。打包进游戏可以，拆出来卖不行。

## 5. Zpix 像素字体 v3.1.9

- **类型**：中文像素字体（`Zpix.ttf`）
- **来源**：<https://github.com/SolidZORO/zpix-pixel-font>
- **作者**：SolidZORO
- **许可**：MIT License
- **义务**：分发时保留 MIT 声明与版权行。

## 6. 待核实项（尚未定论，勿对外宣称干净）

| 项 | 状态 |
|---|---|
| Ren'Py 风格 UI 素材包（自外部收集，约 200+ 套） | **许可未核实**。在核实前不得随公开发行版分发；如已混入，须替换为自产或 CC0 素材 |
| 玩家投稿/委托立绘 | 逐张确认作者授权范围后方可列入公开素材 |

---

## 引入纪律（作者内部规矩，公开以示一致性）

1. 只引入 **MIT / Apache-2.0 / BSD / CC0 / CC BY（可署名）** 类资源；GPL 系 copyleft 代码不进主工程。
2. 先查许可，再落盘，再登记；来源不明的资源一律不用。
3. 代码进 `addons/` 或 `scripts/vendor/`，不改核心；素材进 `art/` 对应子目录。
4. 每次引入同步更新本文件，并在 `CREDITS.md` 补署名。
