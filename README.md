# MCP 知识图谱项目

日常看论文和向老师汇报，可以直接从下表进入。下载 Overleaf 压缩包后，上传整个 ZIP，主文件选 `main.tex`，编译器选 **XeLaTeX**。

| 想做什么 | Paper1 · 图谱修复 | Paper2 · 规则与决策 |
|---|---|---|
| 第一次了解方法和实验 | [入门讲解](Paper1_方法与实验入门讲解.md) | [入门讲解](Paper2_方法与实验入门讲解.md) |
| 看已完成的工作 | [研究进展](Paper1_研究进展汇报.md) | [研究进展](Paper2_研究进展汇报.md) |
| 阅读当前论文 | [英文 PDF](<paper1 merge/main.pdf>) · [中文 PDF](<paper1 merge/main_zh.pdf>) | [英文 PDF](paper2/main.pdf) |
| 改正文或上传 Overleaf | [源码](<paper1 merge/README.md>) · [完整 ZIP](<paper1 merge/paper1_merge_overleaf.zip>) | [源码](paper2/README.md) · [完整 ZIP](paper2/paper2_overleaf.zip) |
| 查某个实验的数据和结果 | [实验导读](<paper1 merge/docs/guides/EXPERIMENTS.md>) | [实验导读](paper2/docs/guides/EXPERIMENTS.md) |

## 目录怎么分

| 目录或文件 | 用途 |
|---|---|
| `paper1 merge/`、`paper2/` | 两篇论文的当前源码、PDF 和 Overleaf 交付包 |
| `paper1/` | 合并前 Paper1 的压缩归档、老师原稿，以及实验使用的画图样式文件 |
| `content_enhancement/`、`evaluate_kg/` | 图谱检查、修复和评价代码 |
| `exps/` | 实验代码、冻结配置、输出和评分结果；[实验索引](exps/README.md) |
| [data/](data/README.md) | 数据集、图谱 CSV、规则测试数据和体育新闻样本 |
| [scripts/](scripts/README.md)、`rule_generate_scripts/` | 数据采集、格式转换和规则工具 |
| `examples/` | 两个独立的图谱构建与实体抽取示例 |
| `tests/` | 离线验证和原有测试 |
| `docs/` | 使用说明、方法解释和目录说明 |
| `archive/` | 旧论文、旧导出包、历史文档和运行日志 |
| `outputs/` | 程序生成的图谱等输出 |
| `kg_server*.py`、`kg_client*.py` 等根目录 Python 文件 | 原有程序入口和模块；保留路径以便现有命令和实验继续使用 |

## 论文目录里的文件都需要吗

- `main.tex`、`sections/`、`figure/`、文献、模板和字体：当前论文的编译输入。
- `main.pdf`：当前阅读版。Paper1 的 `main_zh.pdf` 是完整中文译文。
- `overleaf/` 和 ZIP：从当前源码生成的交付副本。日常修改根目录源码，下载时用 ZIP。
- `docs/`：数学与实验导读、进度、合并说明和投稿材料；不参与论文编译。
- `tools/`、`validation/`：构建工具和核对记录；不需要上传到 Overleaf。
- `archive/`：历史版本和旧材料，已退出当前编译流程，保留以便追溯。

以前从 Overleaf 下载的 [DMKD_submission.pdf](archive/exports/DMKD_submission.pdf) 已归档。老师原稿在本机的 `paper1/zt/`。旧位置与新位置可对照[迁移说明](docs/organization/README.md)。

更新约定：每次修改并完成相应验证后，提交并推送到 `origin/main`。论文源码、PDF 和 Overleaf 交付包同步更新。老师的 `paper1/zt/` 原稿继续仅保留在本地。

## 运行程序

在仓库根目录执行。新服务器用 uv 按锁文件创建本机的 Python 环境。

```bash
uv python install 3.11
uv sync --locked --python 3.11
uv run --locked python kg_server.py
```

增强版入口是 `kg_server_enhanced.py`。服务使用本地配置，示例见 `.env.example` 和 `apis.example`。两个在线示例从环境变量 `SILICONFLOW_API_KEY` 读取密钥，可通过 `uv run --locked python -m examples.kg_example` 或 `uv run --locked python -m examples.LLM_entity_extract` 运行。

下列命令可核对论文交付文件，并运行离线测试。论文检查会比对源码、Overleaf 文件夹和 ZIP 中每个文件的 SHA-256。

```bash
python3 scripts/maintenance/check_repository.py --packages-only
uv run --locked python -m pytest -q tests --ignore=tests/test_llm_connection.py --ignore=tests/test_enhanced_vs_normal.py exps/paper2_rule_verification_20261008/test_review.py
```

论文的本地编译使用 Tectonic。首次使用时需要联网缓存 TeX 宏包，中文稿使用 Noto CJK 字体。导读构建还需要 Pandoc。运行系统的详细说明见[中文手册](docs/usage/SYSTEM_USAGE_ZH.md)和[英文手册](docs/usage/SYSTEM_USAGE_EN.md)。
