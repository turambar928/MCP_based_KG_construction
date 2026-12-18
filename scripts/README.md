# 工具脚本

| 目录 | 用途 |
|---|---|
| `clients/` | 普通版、增强版 MCP 客户端，在根目录用 `uv run python -m scripts.clients.kg_client` 或 `uv run python -m scripts.clients.kg_client_enhanced` 启动 |
| `examples/` | 图谱构建和实体抽取示例 |
| `data_collection/` | 金融、环境和体育新闻采集工具 |
| `documentation/` | 导读 PDF 导出 |
| `converters/` | JSONL、CSV、Neo4j 格式转换 |
| `data_generation/` | 数据准备与缺陷生成 |
| `monitoring/` | 结果检查与进度监控 |
| `maintenance/` | 仓库文件、依赖和论文交付核对 |

论文构建工具在 [Paper1 tools](<../paper1 merge/tools/>) 和 [Paper2 tools](../paper2/tools/)。实验脚本仍在 [exps/](../exps/README.md)。规则建议汇总在 [aggregate_rules.py](../rule_generate_scripts/aggregate_rules.py)。体育样本在 [data/sports/](../data/sports/)，两个体育采集脚本默认把新结果写入 `outputs/sports/`。
