# AI Text Evaluation

Prompt 对比与 AI 文本输出质量评估示例项目。

## 任务列表

- [任务 1：FAQ 回答](task-1-faq.md)
- [任务 2：工单总结](task-2-ticket.md)
- [任务 3：技术文档改写](task-3-doc-rewrite.md)

## 评估标准

以下标准适用于三个任务：

- **正确性**：是否回答出关键事实，是否与输入材料一致
- **幻觉/编造**：是否出现材料中没有的信息
- **术语一致性**：`current_weather`、`temperature`、`windspeed`、`KeyError` 等字段是否准确
- **漏项**：是否遗漏排查步骤、错误原因或验证方式
- **格式清晰度**：是否按现象、排查、根因、解决、验证组织
- **可执行性**：读者能否照着步骤复现或修复

## 相关项目

- Weather API Docs: https://cnhka.github.io/weather-api-docs/
