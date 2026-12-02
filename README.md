# 鹈鹕对照室 · Pelican Compare

2026-09-26 至 2026-12-03 二十二次独立对话生成的「鹈鹕骑自行车」原作对比。

**在线查看：https://unimpl.github.io/pelican-compare/**

| Agent | 模型 | 推理强度 | 作品数 |
| --- | --- | --- | --- |
| Codex | GPT-6 Sol | medium / high / xhigh | 3 |
| Codex | GPT-6 Astra | low / medium / high / xhigh | 4 |
| Codex | GPT-6.1 Sol | medium / high / xhigh | 3 |
| Codex | GPT-6.1 Terra | high / xhigh | 2 |
| Codex | GPT-6.2 Sol | high | 1 |
| Codex | GPT-6.2 Astra | high / xhigh | 2 |
| Iota（个人开发） | GLM-5.3 | medium（默认） | 2 |
| pi | DeepSeek-V4-Flash-0731 | high | 1 |
| pi | GLM-5.3 | high | 1 |
| Antigravity | Gemini 4 Hydrogen | high | 1 |
| Antigravity | Gemini 4 Carbon | medium | 1 |
| Antigravity | Gemini 4 Neon | high | 1 |

按推理强度分组并排展示，支持强度筛选，手机上逐项排列。不同 agent、模型的强度标识不代表相等计算预算；本项目仅展示单次样本，不构成严格模型评测。

## 原作与来源

- `artifacts/` 保存二十二份未经修改的原始作品。
- 2026-09-26 的 Iota 原作是 SVG，额外提供一个仅用于等比展示的 HTML 容器；仍可直接打开 SVG。
- `data.json` 记录 agent、模型、强度、对话开始时间、提示词与原作 SHA-256。`data.js` 是相同数据的离线可用版本。
- Codex 和 pi 的模型、强度来自生成时的 session。两份 pi 会话在发送提示词前均已切换到 high。
- Iota 的模型来自 session；默认 medium 来自作品提供者确认，session 未单独记录推理强度，以 `effortSource: user-provided` 标明。
- 2026-09-26 的 Iota 提示词为 `使用svg实现鹈鹕骑自行车`，其他二十一份为 `使用html + svg 实现 鹈鹕骑自行车`。
- 不发布完整会话、内部 session ID 或本地路径。
- 预览统一使用 1200 × 850 视口等比缩放，打开原作可查看完整交互。

## 本地运行

直接打开 `index.html`，或运行 `python3 -m http.server 8080` 后访问 http://localhost:8080 。无需构建或外部依赖。

## 发布

GitHub Pages 从 `main` 分支根目录发布，`.nojekyll` 禁用 Jekyll 处理。

## 2026-10-03 更新

新增 Codex + GPT-6.1 Sol 的 medium、high、xhigh 三份原作。总计 13 份，作品显示完整对话开始日期，保留 agent 与强度组合筛选。

## 2026-10-12 更新

新增当日最新版 Iota agent + GLM-5.3、默认 medium 的 HTML + SVG 原作。保留 9 月 26 日的 Iota 样本，两份可通过 Iota 筛选并按对话日期区分。未记录具体 agent 版本号；默认强度由作品提供者确认。总计 14 份作品。

## 2026-10-27 更新

新增 Codex + GPT-6.1 Terra 的 high、xhigh 两份原作；模型与强度均来自生成时的会话记录。总计 16 份作品，Codex 筛选下共 12 份。

## 2026-11-18 更新

新增 Codex + GPT-6.2 Sol 的 high，以及 GPT-6.2 Astra 的 high、xhigh 三份原作；模型与强度均来自生成时的会话记录。总计 19 份作品，Codex 筛选下共 15 份。

## 2026-12-03 更新

加入 12 月 2 日的两份 Antigravity 原作，共 21 份。第一份由 Gemini 4 Neon (High) 规划，日志记录写入 HTML 的模型为 `gemini-4-hydrogen-high`。第二份由 Gemini 4 Carbon (Medium) 写入。两份原作均引用 Antigravity 的在线 Tailwind 脚本。

同日加入 Gemini 4 Neon (High) 生成的独立 HTML 原作。Antigravity 筛选下共有 3 份，网站共收录 22 份。
