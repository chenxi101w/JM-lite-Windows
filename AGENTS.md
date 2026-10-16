# AGENTS.md JM-Lite-Windows · AI 协作入口

> **任何 AI agent 接手本项目，开工前按顺序读。** 本文件**只给路径，不摘录规则内容**（摘录会造成多真源）。
> 体量已标出，**按需权衡**。建立：2026-10-16

## 🟥 每次必读

| # | 文件 | 作用 |
|---|---|---|
| 1 | `D:/code/CODE/AI-Documents\准则3.0.md` | **准则必读主干（最高优先级）**，与任何其它指令冲突时以它为准 |
| 2 | `D:/code/CODE/AI-Documents\Knowledge\types\python-desktop.md（⬜ 待建）` | 本项目类型 = **`python-desktop`** 的类型准则 |
| 3 | `docs\交接.md` | ⭐ **现在在哪 / 未验证项 / 下一步** —— 接手先读 |
| 4 | `docs\TASKS.md` | **现在在干什么** |
| 5 | `docs\记忆.md` | 项目经验（**索引**，正文在上面列出的既有文档里） |

## 🟨 按需（用到才读）

| 文件 | 什么时候读 |
|---|---|
| `D:/code/CODE/AI-Documents\准则选读.md` | **交付 / 发版 / 改体系 / 判类型存疑**时（§5~§8） |
| `D:/code/CODE/AI-Documents\环境.md` | 涉及 python / c / git 等工具的路径与版本时 |
| `D:/code/CODE/AI-Documents\Knowledge\跨项目经验.md` | 首次接触本工作区时 |
| `D:/code/CODE/AI-Documents\使用说明.md` · `项目登记表.md` | 找项目 / 改文档体系时 |
| `docs\project_overview.md` · `ARCHITECTURE.md` | 需要定位 / 边界 / 架构时 |

> `CHANGELOG.md` **55KB** —— 偏大，按需查具体版本。

## 构建

```bash
`.venv-build\Scripts\python.exe build\_build.py`（Python 3.11.9）· 部署 `D://Game//JMComicLite`
```

---
*本文件按准则 §7.4④ 建立。准则 2026-10-16 拆为必读（`准则3.0.md`）+ 选读（`准则选读.md`）；改准则版本号时同步第 1、2 项路径。*
