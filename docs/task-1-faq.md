# 任务 1：FAQ 回答

## 输入问题

运行 python weather.py 报 KeyError: 'current_weather'，怎么排查？

## Prompt A

运行 python weather.py 报 KeyError: 'current_weather'，怎么排查？

## 输出 A

报 KeyError: 'current_weather' 通常说明 data 字典里没有 current_weather 这个键。
可能原因：

1. 请求参数写错，比如 latitude/longitude 类型不对，API 返回的是错误 JSON。
2. 接口路径拼错，返回 404。
3. 网络或超时导致没拿到正常数据。

排查：先 print(data) 或 print(resp.text) 看实际返回，再核对 params 和 URL。

## Prompt B

你是技术支持工程师。请回答用户问题：运行 python weather.py 报 KeyError: 'current_weather'，怎么排查？
请按以下结构输出：现象、可能原因、排查步骤、临时解决、验证方式。

## 输出 B
现象：

运行脚本时报 KeyError: 'current_weather'。

可能原因：

1. API 返回错误 JSON（包含 error: true 和 reason），不包含 current_weather。
2. 请求参数类型或拼写错误。
3. URL 路径错误或请求异常。

排查步骤：

1. 打印 resp.status_code 和 resp.text，确认 HTTP 状态与返回内容。
2. 检查 params 中 latitude、longitude 是否为数字，current_weather 是否为 True。
3. 核对 URL 是否为 /v1/forecast。
4. 若返回 JSON 含 error: true，读取 reason。

临时解决：

修正参数或 URL，重新运行。

验证方式：

重新执行 python weather.py，确认能打印 temperature 和 windspeed。

## Prompt C

你是海外技术支持工程师。用户运行 python weather.py 时报错 KeyError: 'current_weather'。
请基于以下已知条件回答：

- 接口可能返回错误 JSON，包含 error: true 和 reason
- 正常响应才包含 current_weather、temperature、windspeed

要求：

1. 只依据给出的信息，不要编造不存在的字段；
2. 按“现象—排查—根因—解决—验证”输出；
3. 用表格列出可能原因和对应检查动作；
4. 如果信息不足，请标出“需用户补充”。

## 输出 C
现象：

运行 python weather.py 报 KeyError: 'current_weather'。

| 可能原因 | 检查动作 |
| --- | --- |
| API 返回错误 JSON（error: true） | 打印 resp.status_code、resp.text，读取 reason |
| latitude/longitude 类型错误 | 检查 params 中是否为数字 |
| URL 路径错误 | 核对是否为 /v1/forecast |
| 未取到正常响应 | 检查网络/超时/SSL 异常 |

排查步骤：

1. 打印 resp.status_code 和 resp.text。
2. 若含 error: true，按 reason 修正参数。
3. 确认 data 中存在 current_weather 再取值。

根因：

通常为参数类型错误或路径错误导致 API 返回错误 JSON。

解决：

修正 params/URL 后重跑。

验证：

重新运行，确认输出 temperature、windspeed。

需用户补充：

- 实际请求 URL
- 实际返回的 JSON 或状态码
- 参数中 latitude 的实际值


## 评估

| 维度 | A | B | C |
| --- | --- | --- | --- |
| 正确性 | 中 | 高 | 高 |
| 幻觉 | 无 | 无 | 无 |
| 术语一致性 | 高 | 高 | 高 |
| 漏项 | 较多 | 中 | 少 |
| 格式清晰度 | 低 | 高 | 高 |

## 结论

C 最稳，B 已够用；A 只适合快速口头回答。
