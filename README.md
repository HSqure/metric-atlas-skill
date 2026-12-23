# Metric Atlas · Codex Skill

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](./LICENSE)

将 CSV 或 JSON 变成可交互的单文件 HTML 数据面板。支持键盘翻页、触摸切换、动画曲线、码表读数、热力图、分布分析和数据导出。

## 使用

将整个 [metric-atlas](metric-atlas) 文件夹复制到 Codex 用户技能目录（默认 ~/.codex/skills/）。在新会话中输入下面的请求。

> 用 $metric-atlas 将这份性能数据做成可翻页的离线面板。

也可以直接用 Node.js 22 运行，无需安装 npm 依赖。

```sh
node metric-atlas/scripts/render.mjs data.csv report.html
```

[输入格式和示例](metric-atlas/references/input.md) · [技能说明](metric-atlas/SKILL.md)

HTML 内嵌全部选用的数据，分享前请检查可见字段。此仓库只包含可安装的技能及预编译渲染器。

## License

Copyright (c) 2026 HSqure

Original work is available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). This is a source-available license. See [the upstream license](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE) for the original text.

SPDX-License-Identifier: LicenseRef-MITNC-1.0

Third-party components retain their [original licenses](THIRD_PARTY_NOTICES.txt).
