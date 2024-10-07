## 获取接口
- 打开 [DeepSeek 开放平台](https://platform.deepseek.com)，注册账号，完成认证并充值；
- 打开 [API Keys 页面](https://platform.deepseek.com/api_keys)，生成一个Key并复制保存，Key 的名字可以随便写；
- 目前 DeepSeek 对白嫖号十分严格，很容易封号，使用前，请先充值至少一块钱；

## 设置应用
- 用文本编辑器打开 `config.json` 文件，然后：
  - 将 `no_key_required` 替换为前面生成的 `API Key`
  - 将 `http://localhost:8080/v1` 替换为 `https://api.deepseek.com`
  - 将 `no_name_required` 替换为 `deepseek-chat`
  - 将 `request_frequency_threshold` 下面的数值修改为 `32`
- 修改完后，你的 `config.json` 文件中的内容看起来应该与下面的示例相似，这就完成设置了。

```json
{
    "api_key": [
        "sk-d0daba12345678fd8eb7b8d31c123456",
        "接口密钥，从接口平台方获取，使用在线接口时一定要设置正确。"
    ],
    "base_url": [
        "https://api.deepseek.com",
        "请求地址，从接口平台方获取，使用在线接口时一定要设置正确。"
    ],
    "model_name": [
        "deepseek-chat",
        "模型名称，从接口平台方获取，使用在线接口时一定要设置正确。"
    ],
    "count_threshold": [
        1,
        "出现次数阈值，出现次数低于此值的词语会被过滤掉，调低它可以抓取更多低频词语。"
    ],
    "request_timeout": [
        180,
        "网络请求超时时间，如果频繁出现 timeout 字样的网络错误，可以调大这个值。"
    ],
    "request_frequency_threshold": [
        32,
        "网络请求频率阈值，单位为 次/秒，值可以小于 1，如果频繁出现 429 代码的网络错误，可以调小这个值。",
        "使用 llama.cpp 运行的本地模型时，将根据 llama.cpp 的配置调整自动设置，无需手动调整这个值。",
        "使用 DeepSeek 等不限制并发数的在线接口时可以调大这个值。"
    ],
    <以下省略 ...>
}
```