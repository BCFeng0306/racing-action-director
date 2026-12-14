# Racing Action Director · H3 赛车追逐与载具特技导演核心 (V3.0)

![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-red.svg) ![Version](https://img.shields.io/badge/Version-3.0.0-green.svg) ![Genre](https://img.shields.io/badge/Action-Racing_%26_Vehicle_Stunts-crimson.svg)

> 专为 MiniMax H3 打造的院线级赛车竞技、高速追逐、特种车拍与载具特技分镜导演插件

> [!IMPORTANT]
> **非商用开源与严禁倒卖声明（CC BY-NC-SA 4.0）**
> 本项目采用 **[CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享 4.0 国际）](./LICENSE)** 协议免费开源，仅供个人学习、非商业创作与技术交流。
> **严禁任何个人或机构将本技能（或其修改版）用于商业售卖、电商/二手平台打包倒卖、付费社群/课程捆绑引流、收费代安装或商业软件集成！** 二次演绎或分发必须保留原仓库署名并以相同非商用协议免费开源。

---

## 核心特性 (Key Highlights)

- **空间顺位零出错三重锁**：内置「四机位三维顺位映射锁 + 实体车身参照车距锁 + 超车不可逆顺位台账」，彻底解决 AI 追车戏前后顺序错乱痛点。
- **跨 15 秒 200km/h+ 满速无缝接力协议**：独创赛道扇区演进与高速动态接力机制，根治多段长追车戏的速度断层与逻辑跳变。
- **院线级特种车拍与 FPV 穿越机机位库**：配备 `30%/70%` 贴后侧车门死锁机位、三大镜头对冲机动、`18°-35°` 压弯三轴 FPV 穿越机与载具特技峰值微距。
- **15s 高频机械微距碎切引擎 & 四大流派**：精细刻画眼神、踏板跟趾、碳陶刹车盘烧红、换挡手刹、钛合金歧管红热与偏时点火回火；全覆盖 F1、WRC 拉力赛、街头改装与 3A 赛车 CG，全程 `1.0x` 极速与纯引擎机械干声。

---

## 仓库目录结构 (Directory Structure)

```text
racing-action-director/
├── LICENSE
├── README.md
├── SKILL.md
├── references/
  ├── fast-cuts-vfx-and-genres.md
  ├── fpv-and-camera-rigs.md
  ├── seam-and-race-logic.md
  ├── spatial-and-mirror-geometry.md
  ├── vehicle-stunts-and-combat.md
```

---

## 快速安装与使用 (Installation)

本仓库采用业界通用的 `SKILL.md` 根目录标准结构，支持 **Antigravity / Claude Code / OpenAI Codex / Cursor / WorkBuddy / CodeBuddy** 等主流 AI Agent 工具开箱即用。

### 方式一：通过 Git 克隆到技能目录（推荐）

进入你所使用的 AI 助手的 `skills` 配置目录，直接克隆本仓库即可自动识别：

```bash
git clone https://github.com/BCFeng0306/racing-action-director.git racing-action-director
```

### 方式二：下载 ZIP 压缩包手动放入

1. 点击本页面右上绿色的 **`<> Code`** 按钮 → 选择 **`Download ZIP`**。
2. 解压后将文件夹重命名为 `racing-action-director`（确保打开该文件夹第一层就能看到 `SKILL.md`）。
3. 将 `racing-action-director` 文件夹放入对应工具的 `skills/` 目录下，重启会话或直接按自然语言调用即可。

---

## 开源许可 (License)

本项目基于 **[CC BY-NC-SA 4.0 (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International)](./LICENSE)** 许可协议发布。
- **允许**：免费学习、非商业视频/图文创作、保留署名的非商业分享与同协议开源改进。
- **禁止**：任何形式的商业使用、打包售卖与闭源分发。
