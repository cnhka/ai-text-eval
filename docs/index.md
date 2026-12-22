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


## 总评估结论

- Prompt A：最快，但结构弱、缺排查/验证、容易遗漏关键信息。
- Prompt B：加入角色与结构后，质量明显提升，适合标准 FAQ / 工单。
- Prompt C：加入约束、表格和缺失信息标注后最稳定，适合对外技术文档、升级研发、知识库评估。

后续默认用 Prompt B 做初稿，Prompt C 做对外文档或升级工单；Prompt A 仅用于快速口头回复。


## 相关项目

- Weather API Docs: https://cnhka.github.io/weather-api-docs/
- Industry Documentation Samples:https://cnhka.github.io/industry-doc-samples/
