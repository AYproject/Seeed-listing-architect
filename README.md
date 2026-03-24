
# Seeed Listing Architect | 商详架构师 Skill
![Version](https://img.shields.io/badge/Release-v1.0.0-blue)
![OpenClaw](https://img.shields.io/badge/OpenClaw-v2026.3.13-red)
![Model](https://img.shields.io/badge/Model-MiniMax_M2.7-orange)
![License](https://img.shields.io/badge/License-MIT-green)

> 专为 Seeed Studio 硬件产品经理设计的自动化商详撰写与审查工具，基于 [OpenClaw](https://openclaw.ai) 架构开发。

## 📖 项目简介

**Seeed Listing Architect** 是一个标准化的 OpenClaw Skill。它的核心业务目标是**减少产品经理商详撰写的工作量。AI 具有丰富的知识库和自主构建相关产品关联度的能力，能够很好弥补产品经理可能出现的考虑不周、缺漏的情况，提高商详展示的全面性和可靠性。**

通过预设的 System Prompt 和底层工具链，本工具可辅助产品与营销团队解决硬件出海中常见的英文表达不地道（Chinglish）、竞品红线违规以及格式不统一等问题，确保输出的商业内容专业、合规。

---

## ✨ 核心功能

本工具支持自动识别用户输入的内容类型，并智能切换至对应的处理工作流：

### 场景一：新产品上架 (PRD -> Listing)
* **触发条件**：发送中文工程 PRD 文件（PDF/Word/Markdown）或纯文本内容。
* **执行逻辑**：
  * **内容翻译与规范化**：输出纯英文内容，统一专业术语，拒绝中式翻译。
  * **合规与红线审查**：自动屏蔽并剔除“竞品对比”内容；过滤海关码 (HTS)、内部物料号等非对外公开发布的信息。
  * **硬件警告提取 (Product Notes)**：自动提取 PRD 中的关键硬件操作警告（如特定引脚的供电限制），并置顶提示，降低潜在的售后客诉风险。
  * **标准化结构输出**：严格遵循 `Short Description` -> `Product Name` -> `Features` -> `Specifications (Markdown 表格)` 的标准模板结构。

### 场景二：已上架页面审查 (URL -> Audit)
* **触发条件**：发送已上架产品的 Bazzar URL 链接。
* **执行逻辑**：
  * **网页内容抓取**：调用底层工具（支持 SPA/动态网页）抓取线上商详文本。
  * **规范性审查**：依据产品规范，检查线上页面是否存在格式遗漏、警告信息未置顶或违规竞品词等问题。
  * **文案优化建议**：评估现有卖点（Features），并提供更具商业转化潜力的英文优化方案。

---

## ⚙️ 运行机制与依赖

1. **指令接管**：通过 `prompts/main.md` 设定 Agent 的基础行为准则与业务规范。
2. **工具协同**：整合 OpenClaw 原生的 `read`（文档读取）与 `http`（网页抓取）能力。
3. **环境要求**：
   * 框架：OpenClaw v2026.3.13 或以上版本。
   * 模型：推荐 MiniMax M2.7 或 GLM-5-Turbo。
   * 权限：目标 Agent 需开启 `tools.profile: "full"`。

---

## 🚀 安装指南

由于部分版本的 CLI 在本地软链接挂载上存在差异，本项目提供了一键安装脚本，支持 Windows / macOS / Linux。

1. **获取代码**：克隆或下载本仓库到本地（建议存放于 `~/.openclaw/skills/` 目录）：
   ```bash
   git clone [https://github.com/your-company/seeed-listing-architect.git](https://github.com/your-company/seeed-listing-architect.git)
   cd seeed-listing-architect
   ```

2. **执行安装**：运行自动配置脚本，该脚本将自动修改 `openclaw.json`，把技能无差别挂载至本地所有存活的 Agent 上：
   ```bash
   node install.js
   ```

3. **重启网关**：使配置即时生效：
   ```bash
   openclaw gateway restart
   ```

---

## 🎮 使用方法

安装完毕并在 IM 渠道（如飞书）唤醒 Agent 后，直接发送对应物料即可：

* **生成商详**：发送 PRD 文档，附言“请根据 PRD 生成标准英文 Listing”。
* **审查商详**：发送商品链接，附言“请审查该页面的合规性并提供优化建议”。

---

*Developed by Seeed Studio PMD-Maker Atom Yang*
