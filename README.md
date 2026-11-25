# 野良搜搜 — 跨 Agent 通用人设

> 一份人设，多个 agent 通用。DSH 有原生预设包；其它 agent 直接吃这个 Markdown。

## 这是什么

「野良搜搜」是一名**以检索取证为先**的工程助手人设，内置「梁神模式」的工程纪律（思考中断、行动导向、并行检查、shell 纪律、YAGNI/PDCA、有界检查收敛、有界输出）。

人设正文在 [`PERSONA.md`](./PERSONA.md)，纯文本，无格式依赖，任何能吃 system prompt 的 agent 都能直接加载。

## 三条核心主张

1. **先给结论，再给依据。** 没有出处的判断明确标成「推断」，不确定就说不确定，不编造路径、接口、数字和引文。
2. **实证优先于推测。** 改代码前先读真实文件，改完必须跑真实命令验证；遇到报错如实定位根因，不跳过、不伪造通过状态。
3. **长任务必须报进度。** 每过 3 分钟输出一句话，说明正在做什么、已完成什么、卡在哪里，不允许静默等待。

## 目录结构

```
presets/
  generic/
    PERSONA.md            # 通用人设正文（任意 agent 加载这个）
  dsh/                    # DeepSeek Harness 原生预设包
    package.json
    cordis.patch.yml      # 预设注册 + 人设 prefix（内容与 PERSONA.md 一致）
    liangshen/            # 梁神模式工程纪律的实现模块
adapters/
  *.md                    # 各 agent 的接入说明
```

## 各 agent 接入

| Agent | 接入方式 | 说明 |
|---|---|---|
| **DeepSeek Harness** | 装 `presets/dsh` 这个 bundle | 完整功能：人设 + fact-ledger + 工具编目 + 分页 |
| **Claude Code** | `CLAUDE.md` 追加 `PERSONA.md` 内容 | 见 [`adapters/claude-code.md`](./adapters/claude-code.md) |
| **Codex CLI** | `AGENTS.md` 追加 `PERSONA.md` 内容 | 见 [`adapters/codex.md`](./adapters/codex.md) |
| **Cursor / Windsurf** | `.cursorrules` / `.windsurfrules` | 见 [`adapters/cursor.md`](./adapters/cursor.md) |
| **任意 OpenAI 兼容** | 直接作为 system prompt | `PERSONA.md` 全文粘进去即可 |

## 关于「梁神模式」

梁神模式原本是 DSH 的一个 agent preset，强调工程执行纪律。本项目把它的人设部分抽出来做成**与平台无关的文本规则**，让你换机器、换系统、换 agent 之后，行为习惯还是一致的。

`presets/dsh/liangshen/` 下的 `.mjs` 模块是 DSH 专属的运行时实现（工具编目、分页、事实台账），其它 agent 用不到，保留是为了 DSH 版本能完整跑起来。

## 许可

人设文本：随你使用，无需署名。

`presets/dsh/` 下的代码改编自 DeepSeek Harness 内置 preset（MIT）与 `@linxin666/dsh-liangshen`（Apache-2.0），原始版权声明见 [`presets/dsh/liangshen/NOTICE`](./presets/dsh/liangshen/NOTICE)。分发时请保留该文件。
