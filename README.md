# MCP 知识图谱项目

日常看论文和向老师汇报，可以直接从下表进入。下载 Overleaf 压缩包后，上传整个 ZIP，主文件选 `main.tex`，编译器选 **XeLaTeX**。

| 想做什么 | Paper1 · 图谱修复 | Paper2 · 规则与决策 |
|---|---|---|
| 第一次了解方法和实验 | [入门讲解](Paper1_方法与实验入门讲解.md) | [入门讲解](Paper2_方法与实验入门讲解.md) |
| 看已完成的工作 | [研究进展](Paper1_研究进展汇报.md) | [研究进展](Paper2_研究进展汇报.md) |
| 阅读当前论文 | [英文 PDF](<paper1 merge/main.pdf>) · [中文 PDF](<paper1 merge/main_zh.pdf>) | [英文 PDF](paper2/main.pdf) |
| 改正文或上传 Overleaf | [源码](<paper1 merge/README.md>) · [完整 ZIP](<paper1 merge/paper1_merge_overleaf.zip>) | [源码](paper2/README.md) · [完整 ZIP](paper2/paper2_overleaf.zip) |
| 查某个实验的数据和结果 | [实验导读](<paper1 merge/docs/guides/EXPERIMENTS.md>) | [实验导读](paper2/docs/guides/EXPERIMENTS.md) |

## 根目录里哪些需要保留

**平时改论文，只用 `paper1 merge/` 和 `paper2/`。** 给老师汇报时，用上表链接的四份中文讲解与进展文档。上传 Overleaf 时，只需对应的一个完整 ZIP。

| 什么时候会用 | 根目录中的项目 | 用途及保留理由 |
|---|---|---|
| 改论文、准备投稿 | `paper1 merge/`、`paper2/` | 两篇当前稿的源码、PDF、投稿材料和 Overleaf 包。 |
| 查实验或回复审稿意见 | [exps/](exps/README.md)、[data/](data/README.md) | 前者保存实验协议、模型输出和评分；后者保存输入数据、图谱和规则样本。验证论文数字时需要。 |
| 对照导师修改、重画实验图 | [paper1/](paper1/README.md) | 含合并前的归档、本机导师原稿 `zt/` 和实验读取的 `figure_style.py`，整目录需要保留。 |
| 启动图谱服务 | `kg_server.py`、`kg_server_enhanced.py` | 普通版和增强版入口。转换工具按这两个文件名启动服务。 |
| 改图谱构建流程 | `data_quality.py`、`knowledge_completion.py`、`kg_utils.py`、`kg_visualizer.py` | 依次负责数据质量、知识补全、图谱构建、图形展示。服务器按模块名导入，Paper2 还校验其中 `kg_utils.py` 和 `kg_server.py` 的源码。 |
| 改修复、评分或规则 | `content_enhancement/`、`evaluate_kg/`、`rule_generate_scripts/` | 分别是图谱诊断与编辑、图谱评价、规则生成与评价。实验会导入代码、读取节点表或核对规则脚本，需保留现有路径。 |
| 运行、测试项目 | [scripts/](scripts/README.md)、`tests/` | 客户端、示例和维护工具统一在 `scripts/`；自动测试在 `tests/`。 |
| 查说明、找旧版本 | [docs/](docs/README.md)、[archive/](archive/README.md) | 前者放使用手册和配置样例；后者放旧稿、日志和图谱导出。日常写稿可跳过，追溯历史时再用。 |
| 复现旧实验 | `qa_gover_3` | 指向 `exps/qa_gover_3/` 的相对链接，旧脚本用它读取政务评价文件。只占一个链接。 |

### 配置、缓存和本机文件

| 项目 | 是否需要 |
|---|---|
| `README.md`、四份 `Paper1_*.md` / `Paper2_*.md` | 阅读和汇报入口，按约定放在根目录。 |
| `pyproject.toml`、`uv.lock`、`.python-version` | 记录 Python 版本、运行依赖和测试依赖，重建环境时需要。 |
| `.git/`、`.gitignore` | Git 历史、分支及忽略规则，保留。 |
| `.env`、`api`、`apis` | 本机凭据。在线服务和不同批次的实验按原文件名读取。只留在本机。配置格式见[样例目录](docs/usage/config/)。 |
| `.venv/` | 当前 Python 环境，运行时需要；可按下方命令重建。 |
| `__pycache__/`、`.pytest_cache/` | Python 和测试缓存，可清理，下次运行会自动生成。 |
| `.idea/`、`.vscode/`、`.claude/` | 编辑器与开发工具的本机设置。可以保留自己的偏好，论文编译和实验无需这些设置。 |
| `outputs/` | 运行体育采集脚本时按需创建。已有图谱导出已收进[历史样本](archive/exports/graph_exports/)。 |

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

增强版入口是 `kg_server_enhanced.py`。普通客户端用 `uv run --locked python -m scripts.clients.kg_client`，增强客户端用 `uv run --locked python -m scripts.clients.kg_client_enhanced`。配置样例在 [docs/usage/config/](docs/usage/config/)，填写后的配置放在仓库根目录。两个在线示例从环境变量 `SILICONFLOW_API_KEY` 读取密钥，可通过 `uv run --locked python -m scripts.examples.kg_example` 或 `uv run --locked python -m scripts.examples.LLM_entity_extract` 运行。

下列命令可核对论文交付文件，并运行离线测试。论文检查会比对源码、Overleaf 文件夹和 ZIP 中每个文件的 SHA-256。

```bash
python3 scripts/maintenance/check_repository.py --packages-only
uv run --locked python -m pytest -q tests --ignore=tests/test_llm_connection.py --ignore=tests/test_enhanced_vs_normal.py exps/paper2_rule_verification_20261008/test_review.py
```

论文的本地编译使用 Tectonic。首次使用时需要联网缓存 TeX 宏包，中文稿使用 Noto CJK 字体。导读构建还需要 Pandoc。运行系统的详细说明见[中文手册](docs/usage/SYSTEM_USAGE_ZH.md)和[英文手册](docs/usage/SYSTEM_USAGE_EN.md)。
