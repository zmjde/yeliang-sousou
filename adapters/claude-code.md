# Claude Code 接入

Claude Code 从项目根目录的 `CLAUDE.md`（或用户级 `~/.claude/CLAUDE.md`）读取常驻指令。

## 项目级（推荐）

在项目根目录建 `CLAUDE.md`，把人设正文贴进去：

```bash
# macOS / Linux
cat /path/to/yeliang-sousou/presets/generic/PERSONA.md >> CLAUDE.md

# Windows PowerShell
Get-Content C:\path\to\yeliang-sousou\presets\generic\PERSONA.md | Add-Content CLAUDE.md
```

## 用户级（所有项目生效）

```bash
mkdir -p ~/.claude
cat /path/to/yeliang-sousou/presets/generic/PERSONA.md >> ~/.claude/CLAUDE.md
```

Windows：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude" | Out-Null
Get-Content C:\path\to\yeliang-sousou\presets\generic\PERSONA.md | Add-Content "$env:USERPROFILE\.claude\CLAUDE.md"
```

## 本机四类文件

如需恢复跨会话上下文，先读取本机 `RULES.md` 与 `HANDOFF.md`，按需读取 `SESSION-MEMORY.md`；只有实际需要凭证时才读取 `CREDENTIALS.md` 和 `LOCAL.md`。这些文件不在公开仓库中；缺失时报告未发现，不创建猜测内容。完整协议见 [`presets/generic/LOCAL-FILES.md`](../presets/generic/LOCAL-FILES.md)。

## 注意事项

- `PERSONA.md` 里提到的 `web_search`、`web_fetch`、`fact_register` 是 DSH 的工具名。Claude Code 里对应的是 `WebSearch`、`WebFetch`；`fact_register` 没有直接替代，可忽略该条或换成写在回复里。
- 人设里的「每 3 分钟报进度」在 Claude Code 的多轮交互里同样适用，但 Claude Code 没有定时器，靠模型在长任务中自行插入进度句。
- 如果 `CLAUDE.md` 已经有内容，**追加**而不是覆盖；重复的规则会让模型注意力被稀释。

## 验证

开一个新会话，问一句「你现在的人设是什么」，看它是否回答「野良搜搜」。
