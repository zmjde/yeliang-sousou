# 修订记录

## 2026-11-25

- 初始化仓库：从 DSH 的「野良搜搜」agent preset 抽取出与平台无关的人设正文 `presets/generic/PERSONA.md`。
- 人设加入一条新纪律：**进度可见**（每 3 分钟输出一句进度）。此条来自用户的全局人设要求，经去重后确认与已有条款无重叠。
- 去重说明：用户全局人设的 7 条要求中，6 条与本预设已有条款重复（先给结论、标「推断」、不确定就说不确定、不编造来源/路径/接口、改前先读文件、改后必验证），已删除不重复写入，仅保留 1 条新增，避免规则稀释模型注意力。
- DSH 原生预设包整理到 `presets/dsh/`，人设正文与 `PERSONA.md` 逐字一致（5928 字符）。
- 新增 `adapters/` 下 Claude Code、Codex CLI、Cursor、DSH 四份接入说明。
- 添加 MIT LICENSE 与第三方声明（DeepSeek Harness MIT、@linxin666/dsh-liangshen Apache-2.0）。
