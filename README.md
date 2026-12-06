# Gemini Deep Research 报告归档 (`gemini-dr`)

本仓库用于归档使用 **Gemini Deep Research** 生成的专题深度研究与交互式可视化报告。每份报告均为单文件 HTML 应用，内置图表、结构化对比视图与交互式选型工具，支持在线浏览或本地离线打开。

---

## 报告目录

### 2026 年 12 月 (`202612/`)

| 报告标题 | 领域标签 | 核心内容摘要 | 浏览 |
| :--- | :--- | :--- | :--- |
| Google Colab 2026 生态全景与工程决策台 | AI 工程 / 云算力 | 演进脉络、CLI & MCP 智能体无头调度、交叉学科范式、算力经济学模拟器与 2026.10 运行时矩阵 | [在线预览](https://ai2401.github.io/gemini-dr/202612/Colab.html) · [源码](202612/Colab.html) |
| 计算化学全景报告：从第一性原理到人工智能驱动的多尺度分子科学 | 计算化学 / AI4Science | 电子结构方法阶梯（GMTKN55）、多尺度耦合与软件栈、亿级数据集与 uMLIP 物理边界、算力碳账本与选型决策器 | [在线预览](https://ai2401.github.io/gemini-dr/202612/CompChem.html) · [源码](202612/CompChem.html) |

---

## 目录结构与命名规范

```text
gemini-dr/
├── README.md
└── YYYYMM/                  # 按月归档，如 202612/
    ├── Colab.html           # 简短英文 PascalCase，避免 URL 中文转义
    └── CompChem.html
```

---

## 阅读方式

- **在线浏览（推荐）**：在 GitHub 仓库 `Settings -> Pages` 中将部署源设为 `main` 分支根目录（`/`），即可通过上方「在线预览」链接直接交互阅读。
- **本地浏览**：克隆仓库后，直接使用现代浏览器打开对应的 `.html` 文件即可（页面依赖 CDN 加载 Tailwind CSS 与 Chart.js，需保持联网以正常渲染样式与图表）。

---

## 提交规范

本仓库采用轻量级 Conventional Commits 规范：

```text
<type>(<scope>): <简明描述>
```

- `feat(YYYYMM)`: 新增调研报告
- `docs(readme)`: 更新目录索引或项目文档
- `fix(YYYYMM)`: 修正报告中的数据、排版或图表问题
- `chore`: 仓库配置、导航页或自动化脚本维护

---

## 内容说明

本仓库中的报告由 Gemini Deep Research 辅助调研、整理并生成交互式视图，文中基准数据与结论均基于对应报告标注的时间节点，仅供学习与技术决策参考；关键工程选型与科研结论请以官方一手文档及实际实验验证为准。
