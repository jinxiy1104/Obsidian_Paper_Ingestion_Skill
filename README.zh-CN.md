# Obsidian Paper Ingestion Skill

[English](README.md) | [中文](README.zh-CN.md)

将学术论文 PDF 自动整理为结构化 Obsidian 笔记。面向使用 Obsidian 管理论文、研究笔记和知识库的科研工作者。

功能：

- PDF 导入与归档
- 元数据提取
- 自动重命名
- Obsidian 笔记生成
- 研究标签生成
- Concept Note 支持
- 中英文笔记生成

一个用于把学术 PDF 转换成结构化 Obsidian 笔记的 agent-readable skill。

这个仓库不是一个应用，也不是后台服务。它提供的是一套轻量的工作流说明：当 AI coding agent 拥有本地文件访问权限时，可以扫描 Obsidian 论文阅读 vault，把 `Inbox/` 里的 PDF 处理成稳定的 PDF 库和 Markdown 论文笔记。

## 它是做什么的

这个 skill 管理一个简单的 Obsidian vault 结构：

```text
PaperReading/
├── Inbox/
├── PDFs/
├── Papers/
├── Concepts/
└── Ideas/
```

对每篇 PDF，agent 应该：

- 读取论文并提取标题、作者、年份、会议或期刊、arXiv ID 等元数据；
- 根据论文标题生成可读文件名；
- 把 PDF 从 `Inbox/` 移动到 `PDFs/`；
- 在 `Papers/` 里创建 Markdown 论文笔记；
- 用 Obsidian wikilink 把笔记链接回 PDF；
- 添加宽泛、可复用的研究标签；
- 根据用户要求生成英文或中文总结；
- 避免重复创建笔记和重复保存 PDF。

它也可以在用户明确要求时创建或更新 `Concepts/` 里的概念笔记。但它不会自动维护概念笔记，不会生成 idea，不会运行后台 watcher，不会创建向量数据库，也不会实现 RAG。

`Ideas/` 是用户自己的区域，skill 不会修改它。

## 语言支持

论文笔记支持英文和中文。输出语言由用户 prompt 决定：

- 用户要求 English、英文，或用英文提问且没有指定其他语言时，生成英文笔记。
- 用户要求 Chinese、中文，或明确要求中文输出时，生成中文笔记。

仓库文档也提供两个版本：

- `README.md`：英文版
- `README.zh-CN.md`：中文版


## 仓库内容

```text
paper-reading/
├── SKILL.md
└── references/
    ├── obsidian-paper-template-en.md
    ├── obsidian-paper-template-zh.md
    └── concept-note-template.md
```

- `paper-reading/SKILL.md` 是核心工作流说明。
- `references/obsidian-paper-template-en.md` 是英文论文笔记模板。
- `references/obsidian-paper-template-zh.md` 是中文论文笔记模板。
- `references/concept-note-template.md` 是概念笔记模板。

## 安装

### Codex

克隆这个仓库，然后把 `paper-reading` 文件夹复制到 Codex skills 目录。

macOS 或 Linux：

```bash
mkdir -p ~/.codex/skills
cp -R paper-reading ~/.codex/skills/paper-reading
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills"
Copy-Item ".\paper-reading" "$env:USERPROFILE\.codex\skills\paper-reading" -Recurse -Force
```

安装后重启 Codex，让它重新发现这个 skill。

### 其他 AI Agent

这个仓库刻意保持 agent-agnostic。只要某个 agent 能读取 Markdown 指令，并且能安全访问本地文件，就可以使用这套工作流。

适配方式：

1. 把 `paper-reading/SKILL.md` 复制或导入到该 agent 的 custom instruction、project rule 或 skill 机制里。
2. 保留 `references/` 文件夹，并确保 agent 能读取其中模板。
3. 从 Obsidian 论文阅读 vault 根目录运行 agent，或明确告诉 agent vault 的绝对路径。
4. 文件系统权限只授予这个 vault 目录。

除非目标 agent 强制要求不同包装格式，否则不建议为不同 agent 维护多份工作流。单一事实来源应该保留在 `paper-reading/SKILL.md`。

## 用法

先创建 vault 文件夹：

```text
Inbox/
PDFs/
Papers/
Concepts/
Ideas/
```

把新 PDF 放进 `Inbox/`，然后让 agent 处理。示例 prompt：

```text
Process my paper inbox.
```

```text
Read the PDF in Inbox and create an English Obsidian paper note.
```

```text
用中文读 Inbox 里的论文，并生成 Obsidian 笔记。
```

概念整理示例：

```text
Create a concept note for Self Distillation based on my paper notes.
```

```text
整理 Self Distillation 这个 concept。
```

## 输出格式

论文笔记包含 YAML frontmatter：

```yaml
---
title:
authors:
year:
venue:
arxiv_id:
pdf_path:
tags:
---
```

正文使用固定结构，方便在 vault 里快速浏览和比较不同论文。

## 设计原则

- 工作流保持简单、可审查。
- 用可读论文标题作为文件名。
- 使用 Markdown 和 wikilink，保持 Obsidian 兼容。
- 不编造缺失的论文元数据或没有证据支持的结论。
- `Concepts/` 只在用户明确要求时更新。
- 永远不修改 `Ideas/`。
- 不引入隐藏服务、后台自动化或外部数据库。

## License

本项目使用 MIT License。详见 [LICENSE](LICENSE)。
