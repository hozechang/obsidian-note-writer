# obsidian-note-writer

适用于 WorkBuddy 和 Codex 的 Obsidian 笔记写作技能。它把技术手册、配置参数和问题排查记录整理成 Markdown 笔记，方便日后查找参数含义、输入格式和验证方法。

## 用途

- **逐节整理技术手册**。沿用已有笔记的目录和命名，为每节补充参数表、上下游关系和 Obsidian 双链。
- **核对参数与示例**。对照手册、实际配置和运行输出，保留真实输入的空格和制表符，并为结论标注文件和行号。
- **沉淀排查过程**。记录手册与实测的差异、待验证项和验证方法，同时更新主题总览。

## 安装

准备好一个已有的 Obsidian 笔记库。下载并解压仓库的 ZIP，将解压得到的 `obsidian-note-writer-main` 文件夹改名为 `obsidian-note-writer`。[下载 ZIP](https://github.com/hozechang/obsidian-note-writer/archive/refs/heads/main.zip)

### WorkBuddy

把 `obsidian-note-writer` 放入 WorkBuddy 的用户级技能目录。如果目录还不存在，可以先创建。参见 [WorkBuddy 自定义技能说明](https://cloud.tencent.com/developer/techpedia/2610/20530)。

| 系统 | 技能文件的最终位置 |
| --- | --- |
| Windows | `%USERPROFILE%\.workbuddy\skills\obsidian-note-writer\SKILL.md` |
| macOS | `~/.workbuddy/skills/obsidian-note-writer/SKILL.md` |

在 WorkBuddy 的技能列表中确认 `obsidian-note-writer` 已启用。如果还没看到它，重新打开 WorkBuddy 后再检查。

### Codex

把 `obsidian-note-writer` 放入 Codex 的用户级技能目录。参见 [Codex 本地技能说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

| 系统 | 技能文件的最终位置 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\obsidian-note-writer\SKILL.md` |
| macOS / Linux | `~/.agents/skills/obsidian-note-writer/SKILL.md` |

在对话里选择 `obsidian-note-writer`，或输入 `$obsidian-note-writer` 调用。在技能列表里找不到时，重新打开 Codex 后再检查。

## 首次使用

可以在提示词里直接写明 Obsidian 笔记库根目录（通常包含 `.obsidian` 文件夹）。如果还没有指定过目录，技能会先询问，确认后再写笔记。后续可以沿用当前对话或项目中已确认的目录。切换笔记库时，在本次请求里给出新的路径。

## 使用示例

在 WorkBuddy 或 Codex 中输入下面任意一段提示词。替换示例中的文件名和笔记库路径，并确保当前工具能读取资料、写入笔记库。

### 整理技术手册的一节

```text
用 obsidian-note-writer 整理《服务配置手册》第 3.2 节「重试策略」。
手册、示例配置 retry.toml 和运行日志 retry.log 都在当前工作区。
把笔记写入「<笔记库根目录>」下的「服务配置」主题，沿用已有模板。
列出参数的作用、取值和易错点，引用示例配置中的原文。
说明该看日志里的哪些字段确认配置生效。把资料之间的差异和未验证项记下来，并更新主题总览。
```

### 记录一次配置排查

```text
用 obsidian-note-writer 把当前对话中的「修改超时配置后仍使用旧值」排查过程整理成笔记。
保存到当前项目已确认的笔记库中的「服务配置」主题，并链接到已有的超时参数笔记。
写清楚现象、复现条件、实际输出，以及如何确认修复生效。
把已验证的结论标上来源，尚未验证的假设加入待验证清单。
```

完整的笔记模板、命名规则和自检清单见 [SKILL.md](SKILL.md)。
