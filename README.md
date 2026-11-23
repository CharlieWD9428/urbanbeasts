# 都市猛兽 · Urban Beasts

像素风**生活模拟**游戏，Godot 4 开发。舞台是维斯塔港（Vestaport）。免费，无内购，无付费解锁。

当前阶段：Alpha 开发中（版本号见 itch.io 页面与游戏主菜单右下角）。

本仓库当前放许可证、第三方声明、致谢与防骗说明；**游戏本体（源码与构建产物）后续入库**。

---

## 官方渠道

| 渠道 | 地址 | 用途 |
|---|---|---|
| itch.io | <https://charliewalter.itch.io/urbanbeasts> | 下载 |
| GitHub | <https://github.com/CharlieWD9428/urbanbeasts> | 仓库与源码 |
| 爱发电 | <https://ifdian.net/a/CharlieWalter> | 自愿赞助（不解锁任何内容） |
| 邮箱 | urban_beasts@qq.com | 问题、合作、源码申请 |
| 玩家群 | QQ 729499942 / 203674859 | 反馈与闲聊 |

任何第三方平台上花钱买到的「都市猛兽」都是盗卖，请立刻退款并向平台举报。本作没有任何收费版本、没有「豪华版」、没有「内测资格」。

---

## 许可总表

| 内容 | 范围 | 许可证 | 商用 |
|---|---|---|---|
| **代码与构建配置** | GDScript、场景、shader、导出配置、构建脚本、工具脚本 | **GPL-3.0**（全文见 [`LICENSE`](LICENSE)） | 允许，衍生作品须以 GPL-3.0 发布并保留版权与许可声明 |
| **功能性文本** | UI 标签、系统提示、菜单与按钮文案等 | **GPL-3.0** | 同上 |
| **剧情与设定文本（含各语言翻译）** | 对白、剧情、角色设定、地名与世界设定，以及它们的全部译文 | **CC BY-NC-SA 4.0**（全文见 [`LICENSES/CC-BY-NC-SA-4.0.txt`](LICENSES/CC-BY-NC-SA-4.0.txt)） | **禁止**，改编须署名并以相同许可发布 |
| **美术素材** | 像素图、瓦片、立绘、UI 图片 | **CC BY-NC-SA 4.0** | **禁止**，改编须署名并以相同许可发布 |
| **音乐与音效** | Eric Matyas 作品 | **CC BY 4.0** | 允许，**必须署名** |
| **部分音效/瓦片** | Kenney 素材包 | **CC0 1.0** | 允许，免署名 |
| **像素字体** | Zpix v3.1.9（SolidZORO） | **MIT** | 允许 |
| **游戏引擎** | Godot Engine | **MIT** | 允许 |

**构建产物是聚合体**：里面同时含 GPL-3.0 的代码、CC BY-NC-SA 4.0 的美术与剧情、CC BY 4.0 的音乐、CC0 的第三方素材、MIT 的字体与引擎。各组件**分别适用各自的许可**，不能把整个发行包笼统称作「GPL-3.0」。

第三方件逐条登记在 [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)，署名清单在 [`CREDITS.md`](CREDITS.md)，聚合说明见 [`NOTICE.md`](NOTICE.md)。

---

## 源码与 GPL-3.0

**GPL-3.0 覆盖的是**：代码、场景、shader、导出配置、构建脚本、工具脚本、不含第三方或 NC 素材的文档，以及 UI/系统类功能性文本。

**不包括**：美术素材、剧情与设定文本及其翻译（CC BY-NC-SA 4.0）、音乐音效（CC BY 4.0）、第三方素材与字体引擎（各自的许可）。GPL-3.0 与 CC BY-NC-SA 4.0 不兼容，同一份文件不能同时套两套许可；本作按「聚合体」处理：代码与素材分目录、分文件存放，各自标注许可，构建时再聚合。

源码正在整理入库。目标状态是**在同一下载页（itch.io 页面）与本仓库提供与发行版本对应的源码**。过渡期按 GPL-3.0 §6(d) 以**书面要约**提供，条款如下：

- 要约覆盖本仓库公开的每个发行版本，**自该版本发布之日起至少 3 年内有效**；
- **对任何第三方开放**，不限于购买者或特定对象；
- 获取方式：发邮件到 **urban_beasts@qq.com**，标题写「源码申请 + 版本号」，说明需要的版本；作者给出可下载地址（源码包或本仓库对应提交）；
- 收取的费用**不超过提供源码的实际成本**（正常情况下为 0）；
- 发行时随包附上 `SOURCE_OFFER.txt`（模板见本仓库根目录）。

---

## 你可以做什么

- **玩、录、直播、做视频**：不用问，标注出处即可。
- **只改代码的 Mod**：可以商用，但衍生作品须以 **GPL-3.0** 发布，并保留版权与许可声明（建议署名 CharlieWalter / Urban Beasts）。
- **含美术或剧情改编的 Mod**：**不可商用**，须署名，并以 **CC BY-NC-SA 4.0** 发布改编素材。
- **抄代码做自己的游戏**：可以，但你的项目须以 GPL-3.0 开源并保留声明。
- **重绘立绘、改编剧情、翻译剧情**：欢迎，受 NC + SA 约束（禁商用、须署名、须同许可）。
- **翻译 UI 与系统文案**：属功能性文本，按 GPL-3.0 处理。

## 你不可以做什么

- 把**本作整体**（含 CC BY-NC-SA 的美术与剧情）或其中的**美术、剧情素材**拿去卖，包括打包成「整合包」、卖「资源」、卖「下载链接」。
- 把美术或剧情用在**商业项目**里，或洗图后宣称原创。
- 去掉版权声明与许可声明再分发。
- 用本作名义开付费群、卖「内测号」「赞助码」「官方授权」——这是诈骗，不是二创。
- 把「都市猛兽」「Urban Beasts」「Vestaport」及官方 Logo 当作自己产品的名称，或用于让人误以为你的作品是本作官方出品。

> 单看 GPL-3.0，任何人都可以给**剥离了美术与剧情的纯代码**定价出售；但完整游戏包内含 CC BY-NC-SA 美术与剧情，任何付费分发都构成对 NC 素材的商业使用，因此**整个游戏包不可售卖**。

---

## English (short version)

**Urban Beasts** (stage name: *Vestaport*) is a free pixel-art **life simulation** game built with Godot 4. No in-app purchases.

This repository hosts licenses, third-party notices, credits and an anti-scam statement. The game itself (source and builds) will be added here later.

- **Code & build config** (scripts, scenes, shaders, export config, build/tool scripts) and **functional UI text**: GPL-3.0. Until the source is in this repository, corresponding source is available on written request per GPL-3.0 §6(d) — valid for at least 3 years from each release, open to any third party, at no more than the cost of distribution. Email `urban_beasts@qq.com` with the version number.
- **Art & story text (including all translations)**: CC BY-NC-SA 4.0 — non-commercial, attribution, share-alike.
- **Music & SFX** by Eric Matyas (soundimage.org): CC BY 4.0 — attribution required.
- **Kenney assets**: CC0 1.0. **Zpix font**: MIT. **Godot Engine**: MIT.
- **Builds are aggregates**: the code is GPL-3.0, art/story are CC BY-NC-SA 4.0, music is CC BY 4.0, third-party assets keep their own licenses. Each component keeps its own license.

Official pages: <https://charliewalter.itch.io/urbanbeasts> and this GitHub repository.

**You may not:**

- Sell this game as a whole, or sell/pack its art or story assets (CC BY-NC-SA 4.0) — including "asset packs" and resold download links.
- Use its art or story in commercial projects, or trace/redraw them and claim they are original.
- Redistribute without the copyright and license notices.
- Run paid groups or sell "beta keys / sponsor codes / official licenses" in this game's name — that is fraud, not fan work.
- Use the names "Urban Beasts / 都市猛兽 / Vestaport" or the official logo as your own product name, or in a way that suggests you are the official source.

If you paid for this game anywhere else, you were scammed — ask for a refund and report the seller.

---

## 仓库文件

| 文件 | 内容 |
|---|---|
| [`LICENSE`](LICENSE) | GPL-3.0 全文 |
| [`SOURCE_OFFER.txt`](SOURCE_OFFER.txt) | 随发行包附带的源码书面要约模板 |
| [`ASSETS_LICENSE.md`](ASSETS_LICENSE.md) | 美术/剧情许可范围说明 |
| [`LICENSES/CC-BY-NC-SA-4.0.txt`](LICENSES/CC-BY-NC-SA-4.0.txt) | CC BY-NC-SA 4.0 法律文本全文 |
| [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) | 第三方代码/素材/音乐逐条登记 |
| [`NOTICE.md`](NOTICE.md) | 版权声明、GPL 适用范围与聚合说明 |
| [`CREDITS.md`](CREDITS.md) | 署名清单 |
| [`docs/PLAYER_NOTICE.md`](docs/PLAYER_NOTICE.md) | 游戏内「玩家须知」原文 |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | 反馈与贡献规则 |
| [`SECURITY.md`](SECURITY.md) | 漏洞与盗卖举报 |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | 行为准则 |

---

*Copyright (C) 2026 CharlieWalter。本作由一人开发，AI 辅助（插画为 AI 草图 + 作者精修，代码亦有人工智能辅助），已在游戏内如实声明。*
