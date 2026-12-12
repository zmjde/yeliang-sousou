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

## 工具名映射

| PERSONA.md 里写的 | Codex CLI 里的 |
|---|---|
| `web_search` | 无内置，需配 MCP 或跳过该条 |
| `web_fetch` | 无内置，需配 MCP |
| `read` / `grep` | `cat` / `rg` 经 shell |
| `fact_register` | 无对应，忽略 |

Codex 的工具面较窄，检索取证那几条要按实际能力裁剪；**结论先行、出处标注、改完必验、进度可见**这四条核心纪律与工具无关，照常生效。
