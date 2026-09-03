# 图片分层skill

将平面图片重建为分层 PSD 的 Codex 技能。使用内置 GPT Image 2 原位隔离重绘非文字元素，再通过透明化、逐行文字重建和 JSON Bridge 合成可编辑的 Photoshop 文件。

技能显示名称：**图片分层skill**

调用标识：`$image-layering-skill`

## 安装

在支持技能安装的 Codex 中发送：

```text
请将 https://github.com/ping988/image-layering-skill 安装为本地 Codex skill。
```

也可以下载本仓库，将整个文件夹保存为 `image-layering-skill`，放到你的 Codex 技能目录：`$CODEX_HOME/skills`；未设置 `CODEX_HOME` 时使用 `~/.codex/skills`。Windows 默认位置为 `%USERPROFILE%\.codex\skills`。保留 `SKILL.md`、`agents/` 与 `references/` 的相对位置，已有同名技能时先检查，避免直接覆盖。

## 使用

上传原图后说：

```text
使用图片分层skill，把这张图转成分层 PSD，保留可编辑文字，最终只交付一个 PSD 文件。
```

也可以显式使用 `$image-layering-skill`。如果只需要分层方案或提示词，请在请求中说明。

## 工作流程

1. 查看原图，规划不超过 10 个主要非文字视觉核心。
2. 使用内置 GPT Image 2 分别生成完整背景和各目标的同画布白底元素图。
3. 检查位置、比例、轮廓与内容一致性。
4. 使用 Python 处理白底透明化、OCR、SVG 文字及 UTF-8 `manifest.json`。
5. 使用 Node.js 读取 manifest，写入非文字图层和真实可编辑 Type Layer。
6. 回读 PSD 并检查合成效果，默认最终交付一个 PSD。

Logo 内部文字整体保留。普通文字逐行重建，避免栅格预览冒充可编辑文字。透明化时保护白色主体、高光和半透明边缘。

## 运行条件与当前状态

- 需要提供内置 GPT Image 2 工具的 Codex 环境。工具不可用时会停止并说明原因，不会自动改用其他模型或 CLI。
- 完整转换还需要 Python、Node.js、OCR 能力、相应字体，以及支持写入 PSD Type Layer 的合成库。
- 本仓库提供技能指令、提示词模板和数据约定，不附带独立的一键转换程序。具体处理与合成脚本由 Codex 按当前图片和运行环境准备。
- 已检查技能格式、UTF-8 编码、引用路径和 manifest 示例；尚未完成实图到 PSD 的端到端测试。
- 平面图重建存在误差，不承诺恢复原始 PSD 工程。只有实际在 Photoshop 中打开过，才会标记为已完成 Photoshop 实机验证。

## 文件

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 技能入口、执行步骤与验收要求 |
| [agents/openai.yaml](agents/openai.yaml) | 显示名称和默认调用提示词 |
| [references/prompts.md](references/prompts.md) | 背景重建、白底元素及定向重试模板 |
| [references/manifest.md](references/manifest.md) | JSON Bridge 数据约定与示例 |

## 整理来源

根据提供的《Gpt_image_2图片转PSD提示词.pdf》整理。对原文两处含糊表述的处理已记录在 `SKILL.md` 中。仓库发布的是整理后的技能文件，不包含原 PDF 或用户图片。
