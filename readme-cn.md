# Less is more ui design

一个面向多平台的 Agent Skill，用于设计清晰、高效、实用的用户界面与演示文稿。

**核心理念：** 保留必要含义，压缩表达方式；按照 MECE 原则组织信息；遵循目标平台惯例；移除无助于理解或完成任务的装饰。

## 适用范围

- PowerPoint、Keynote 和 Google Slides
- 网站、SaaS 产品和管理系统
- 原生桌面应用
- 原生移动应用
- BI 仪表板和数据密集型界面
- 引导、空状态、错误、对话框、上传、支付等专用页面
- 界面审查与改版

## 仓库结构

```text
Less is more ui design/
├── SKILL.md
├── readme-en.md
├── readme-cn.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── .gitignore
└── references/
    └── design-systems.md
```

## 安装与使用

本仓库遵循 Agent Skills 形式，入口文件为根目录下的 `SKILL.md`。

- **Codex / 兼容的 Agent：** 将此 skill 文件夹放入产品支持的 skills 目录，并保留 `Less is more ui design/SKILL.md` 结构。
- **Claude / 兼容产品：** 使用产品支持的 skill 导入方式导入整个文件夹。
- **其他 AI 产品：** 如果支持 Agent Skills，可导入文件夹或 ZIP；否则将 `SKILL.md` 内容加入自定义指令或知识库。

各产品的安装路径和 ZIP 支持会因版本而异，请查阅对应产品的当前文档。

## 默认设计偏好

- 先选择与交付媒介匹配的工作流。
- 尤其在专业工具和业务系统中，优先保证有用的信息密度与操作效率。
- 视觉风格应适配产品、品牌、受众、任务和平台，不强制一种审美。
- 有研究工具时，查阅官方平台规范和成熟产品设计系统。
- 用 MECE 分类合并重叠信息、减少重复。
- 压缩呈现方式时保留必要含义。
- 每页装饰都应服务于该页内容，不套用通用装饰模板。
- 多页交付按大纲、规范、逐页设计与验收、整体复核的顺序推进。

## 设计参考

官方文档链接与参考选择方式见 [`references/design-systems.md`](references/design-systems.md)。

## 贡献

请参阅 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 版本记录

请参阅 [`CHANGELOG.md`](CHANGELOG.md)。

## 许可

本仓库暂未包含开源许可证。如果计划公开仓库并授予他人复用、修改或再分发的权利，请先选择许可证。添加许可证前，默认适用版权规则。
