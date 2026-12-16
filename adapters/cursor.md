# Cursor / Windsurf / 其它编辑器 Agent 接入

这类工具的规则文件路径各不相同，内容都是同一份 `PERSONA.md`。

## Cursor

项目根目录建 `.cursor/rules/yeliang-sousou.mdc`：

```bash
mkdir -p .cursor/rules
{ echo '---'; echo 'description: 野良搜搜 — 检索取证优先'; echo 'alwaysApply: true'; echo '---'; echo; cat /path/to/yeliang-sousou/presets/generic/PERSONA.md; } > .cursor/rules/yeliang-sousou.mdc
```

老版本 Cursor 用根目录 `.cursorrules`，直接把 `PERSONA.md` 内容粘进去。

全局规则：Cursor Settings → Rules → User Rules，粘贴 `PERSONA.md`。

## Windsurf

项目根目录 `.windsurfrules`，或全局 `~/.codeium/windsurf/memories/global_rules.md`。

## Cline / Roo Code

`.clinerules` 文件或 `.clinerules/` 目录，内容同 `PERSONA.md`。

## Zed / Continue

`AGENTS.md`（Zed）或 `.continue/rules/` 下的 Markdown（Continue）。

## 本机四类文件

如需恢复上下文，先读取本机 `RULES.md` 与 `HANDOFF.md`，按需读取 `SESSION-MEMORY.md`；只有实际需要凭证时才读取 `CREDENTIALS.md` 和 `LOCAL.md`。这些文件不在公开仓库中；缺失时报告未发现，不创建猜测内容。完整协议见 [`presets/generic/LOCAL-FILES.md`](../presets/generic/LOCAL-FILES.md)。

## 通用原则

不管哪个工具，接入都是三步：

1. 读 `presets/generic/PERSONA.md`
2. 粘进该工具的规则文件（项目级或用户级）
3. 重启或开新会话，问「你的人设是什么」验证生效

**不要重复粘贴。** 先看现有规则文件里有没有相同条款，重复会让模型注意力被稀释，反而削弱规则强度。
