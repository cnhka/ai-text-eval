# 任务 3：技术文档改写

## 输入问题

请求参数：

latitude：纬度，数值类型，成都示例 30.67

longitude：经度，数值类型，成都示例 104.06

current_weather：布尔值，请求当前天气时传 True

返回字段：

current_weather 对象包含 temperature（°C）和 windspeed（km/h）。

## Prompt A
请润色以下 API 参数说明，使其更清晰：

[请求参数：

latitude：纬度，数值类型，成都示例 30.67

longitude：经度，数值类型，成都示例 104.06

current_weather：布尔值，请求当前天气时传 True

返回字段：

current_weather 对象包含 temperature（°C）和 windspeed（km/h）。]

## 输出 A

请求参数：

- latitude：纬度，数值类型，示例 30.67（成都）
- longitude：经度，数值类型，示例 104.06（成都）
- current_weather：布尔值，请求当前天气时传 True

返回字段：

- current_weather 对象包含 temperature（单位 °C）和 windspeed（单位 km/h）。

## Prompt B

你是技术文档工程师。请把以下 API 说明改写成面向非技术读者也能看懂的版本：

[请求参数：

latitude：纬度，数值类型，成都示例 30.67

longitude：经度，数值类型，成都示例 104.06

current_weather：布尔值，请求当前天气时传 True

返回字段：

current_weather 对象包含 temperature（°C）和 windspeed（km/h）。]

要求：保留所有字段名和单位，不新增未给出的参数。

## 输出 B

要查天气，需要告诉接口三个信息：

1. 纬度：数字，例如成都的 30.67。
2. 经度：数字，例如成都的 104.06。
3. 是否要当前天气：填 True。

接口返回的当前天气里会包含：

- temperature：温度，单位摄氏度。
- windspeed：风速，单位 km/h。

## Prompt C

你是技术文档工程师。请把以下 API 说明改写成“操作步骤 + 错误码表”格式：

[请求参数：

latitude：纬度，数值类型，成都示例 30.67

longitude：经度，数值类型，成都示例 104.06

current_weather：布尔值，请求当前天气时传 True

返回字段：

current_weather 对象包含 temperature（°C）和 windspeed（km/h）。]

要求：

1. 不改变字段名、类型和单位；
2. 增加“常见错误”表，但只列可由现有信息推断的：400 参数错误、404 路径错误；
3. 不要编造其他状态码；
4. 输出 Markdown。

## 输出 C

## 请求参数

| 参数 | 类型 | 示例 | 说明 |
| --- | --- | --- | --- |
| latitude | 数值 | 30.67 | 纬度，成都示例 |
| longitude | 数值 | 104.06 | 经度，成都示例 |
| current_weather | 布尔值 | True | 请求当前天气时传 True |

## 返回字段

`current_weather` 对象包含：

| 字段 | 单位 | 说明 |
| --- | --- | --- |
| temperature | °C | 温度 |
| windspeed | km/h | 风速 |

## 操作步骤

1. 准备 `latitude`、`longitude`、`current_weather` 参数。
2. 发送 GET 请求。
3. 读取响应中的 `current_weather.temperature` 和 `current_weather.windspeed`。

## 常见错误

| 状态码 | 可能原因 |
| --- | --- |
| 400 | 参数类型或取值错误（如 latitude 传成字符串） |
| 404 | URL 路径错误 |

## 评估

| 维度 | A | B | C |
| --- | --- | --- | --- |
| 正确性 | 高 | 高 | 高 |
| 幻觉 | 无 | 无 | 无 |
| 术语一致性 | 高 | 高 | 高 |
| 漏项 | 少 | 中 | 少 |
| 格式清晰度 | 中 | 中 | 高 |
| 可执行度 | 中 | 中 | 高 |

## 结论

C 最适合技术文档/API 说明；B 适合非技术读者；A 适合作为参数表草稿。
