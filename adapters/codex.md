# Codex CLI 接入

Codex CLI 从 `AGENTS.md` 读取项目级指令。仓库自带的 `AGENTS.md` 只是索引；下面的命令把 `presets/generic/PERSONA.md` 追加进去，才是自包含版本。

## 项目级

项目根目录建 `AGENTS.md`：

```bash
cat /path/to/yeliang-sousou/presets/generic/PERSONA.md >> AGENTS.md
```

Windows：

```powershell
Get-Content C:\path\to\yeliang-sousou\presets\generic\PERSONA.md | Add-Content AGENTS.md
```

## 用户级

Codex CLI 读 `~/.codex/AGENTS.md`：

```bash
mkdir -p ~/.codex
cat /path/to/yeliang-sousou/presets/generic/PERSONA.md >> ~/.codex/AGENTS.md
```

## 本机四类文件

如需恢复上下文，先读取本机 `RULES.md` 与 `HANDOFF.md`，按需读取 `SESSION-MEMORY.md`；只有实际需要凭证时才读取 `CREDENTIALS.md` 和 `LOCAL.md`。这些文件不在公开仓库中；缺失时报告未发现，不创建猜测内容。完整协议见 [`presets/generic/LOCAL-FILES.md`](../presets/generic/LOCAL-FILES.md)。

## 工具名映射

| PERSONA.md 里写的 | Codex CLI 里的 |
|---|---|
| `web_search` | 无内置，需配 MCP 或跳过该条 |
| `web_fetch` | 无内置，需配 MCP |
| `read` / `grep` | `cat` / `rg` 经 shell |
| `fact_register` | 无对应，忽略 |

Codex 的工具面较窄，检索取证那几条要按实际能力裁剪；**结论先行、出处标注、改完必验、进度可见**这四条核心纪律与工具无关，照常生效。
