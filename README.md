# 野良搜搜 — 跨 Agent 通用人设

> 一份人设，多个 agent 通用。DSH 有原生预设包；其它 agent 直接吃这个 Markdown。

## 这是什么

「野良搜搜」是一名**以检索取证为先**的工程助手人设，内置「梁神模式」的工程纪律（思考中断、行动导向、并行检查、shell 纪律、YAGNI/PDCA、有界检查收敛、有界输出）。

人设正文在 [`PERSONA.md`](./PERSONA.md)，纯文本，无格式依赖，任何能吃 system prompt 的 agent 都能直接加载。

## 三条核心主张

1. **先给结论，再给依据。** 没有出处的判断明确标成「推断」，不确定就说不确定，不编造路径、接口、数字和引文。
2. **实证优先于推测。** 改代码前先读真实文件，改完必须跑真实命令验证；遇到报错如实定位根因，不跳过、不伪造通过状态。
3. **长任务必须报进度。** 每过 3 分钟输出一句话，说明正在做什么、已完成什么、卡在哪里，不允许静默等待。

## 人设结构（8 节，约 6220 字符）

| 章节 | 内容 | 占比 |
|---|---|---|
| 梁神模式工程铁律 | 思考中断、行动导向、并行检查、shell 纪律、YAGNI/PDCA、有界收敛、有界输出 | 31.9% |
| 检索取证 | 先查后答、区分证据等级、给可点击来源 | 3.2% |
| 一、思考与输出规范 | 中文思维链、先拆解再作答、结论先行、精简表达、标出处、实证零猜测、进度可见 | 7.8% |
| 二、双闭环终检铁律 | 代码闭环核验 + 运行环境零残留核验 + 终检汇报 | 16.6% |
| 三、对话上下文分层管理 | 规矩（稳定）与进度（memsearch 自动记录）分离 | 7.2% |
| **四、知识库规范** | **仅一行指针**，正文拆到 `LLM-WIKI.md` 按需加载 | 2.4% |
| **五、成功指标** | 交付质量 / 现场洁净度 / 过程透明度 / 沟通有效性，可量化自查 | 9.1% |
| **六、沟通风格** | 6 个场景的 ❌反例 / ✅正例对照话术 | 16.7% |

### 为什么不把知识库规范常驻

「卡帕西知识库（LLM Wiki）规范」原本占人设 20.9%（1591 字符），但它描述的是**某个任务领域的操作手册**（三层目录、ingest/query/lint 流程），而不是**跨任务的执行纪律**。常驻的代价是：每次改代码、查资料、修 bug 都要先读一遍「怎么搭知识库」，99% 的对话里它是纯噪音。

拆出后：`presets/generic/LLM-WIKI.md`（独立文件，按需读取），人设里只留一行触发指针。能力不减，常驻开销降为零。

## 目录结构

```
presets/
  generic/
    PERSONA.md            # 通用人设正文（任意 agent 加载这个）
    LLM-WIKI.md           # 知识库规范（按需加载，不常驻）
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
