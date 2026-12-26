# 软件测试技术实验

## 实验内容

| 主题 | 工具 | 交付物 |
| 接口测试 | Postman / Collection Runner | `天气预报接口测试.postman_collection.json` |

## 说明

- 被测接口：接口盒子 天气预报 API（`https://cn.apihz.cn/api/tianqi/tqyb.php`）
- 共 5 个请求（2 个正向、3 个反向）、20 条断言
- 断言分四层：传输层（HTTP 状态）、性能层（响应时间）、业务层（body.code/msg）、数据层（字段取值与类型）
- 执行结果：5 requests / 20 assertions / 20 passed / 0 failed，平均响应 219 ms

> 集合中的 `id` 与 `key` 已替换为占位符 `YOUR_API_ID` / `YOUR_API_KEY`，导入后需填写自己的接口密钥才能运行。
