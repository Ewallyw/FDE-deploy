# archive 说明

日期：2026-12-31
原因：项目收敛为「知识树 + 教程设计」两件主线产物，其余前期产出一律移入本目录留档，不删除。

## 搬了什么

目录内保留原相对路径，原路径加 `archive/` 前缀即当前位置。

| 现位置 | 原路径 | 文件数 | 大小 | 内容 |
| --- | --- | --- | --- | --- |
| archive/2026-12-31-FDE部署-脉络总纲.md | 2026-12-31-FDE部署-脉络总纲.md | 1 | 77K | 七段 S0–S6 × 五层 L0–L4 的脉络总纲（1194 行、58 表）；已被 docs/tree 树状图谱取代为入口 |
| archive/docs/modules | docs/modules | 16 | 504K | M0–M6 七份模块知识图谱（md + graphs/M*.json）、总索引、单文件浏览器 html |
| archive/docs/research | docs/research | 13 | 228K | 调研底稿：范式与角色、咨询、建模、AI 构建与全栈、部署运营与移交、参考项目 v1/v2、外部实践核验、教程失配诊断 |
| archive/docs/review | docs/review | 4 | 100K | 四份独立审查记录：脉络、参考项目与图谱浏览器、树状图谱、模块图谱 |

合计 34 个文件、约 912K。

## 仍留在原处的

- `docs/tree/`：树状图谱 md、spec、tree.json、sub/ 五份子树（13 个文件，580K）——主线产物。
- `docs/tutorial/`：教程体系设计方案、单篇模板（2 个文件，24K）——主线产物。
- 八个课程资料目录、`.alma-snapshots/`：非本项目产出，未动，且已进 `.gitignore` 不入库。

## 引用现状

`docs/tree/` 与 `docs/tutorial/` 正文里仍写着 `docs/research/…`、`docs/modules/…`、根目录总纲等旧路径，这是移动前的原文，按其指针找文件时把 `docs/` 换成 `archive/docs/`、根目录总纲换成 `archive/2026-12-31-FDE部署-脉络总纲.md` 即可。正文未改。
