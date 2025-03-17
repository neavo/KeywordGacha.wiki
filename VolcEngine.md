## 获取接口
- 打开 [火山引擎](https://volcengine.com/L/F_0BpH2NHyg)，注册账号，完成认证；
- 打开 [API Key 管理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey)
  - 点击 `创建 API Key` 按钮，输入一个名称并点击按钮确认
  - 返回 `API Key` 列表后，点击 `小眼睛图标` 取消隐藏，然后复制密钥
- 打开 [在线推理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/endpoint)
  - 点击 `创建推理接入点` 按钮，选择 `DeepSeek-V3` 模型，输入一个名称并点击右侧按钮确认
  - 返回 [在线推理页面](https://console.volcengine.com/ark/region:ark+cn-beijing/endpoint)
  - 在列表中会出现刚刚创建的接入点，记录下 `ep-xxx` 形式的接入点名称

> ![01](https://github.com/user-attachments/assets/2e1073ad-451b-4bd6-b321-364140af7521)
> ![02](https://github.com/user-attachments/assets/6fba421f-add7-4b1e-a632-b3480ced6933)
> ![03](https://github.com/user-attachments/assets/f4a65fe4-790f-4237-9d9e-524706ecf7fe)

## 设置应用
- 用文本编辑器打开 `config.json` 文件，然后：
  - 将 `no_key_required` 替换为前面生成的 `密钥`
  - 将 `http://localhost:8080/v1` 替换为 `https://ark.cn-beijing.volces.com/api/v3`
  - 将 `no_name_required` 替换为 `ep-xxx 形式的接入点名称`
  - 将 `request_frequency_threshold` 下面的数值修改为 `64`
- 修改完后，你的 `config.json` 文件中的内容看起来应该与下面的示例相似，这就完成设置了。

```json
{
    "api_key": [
        "889f9078-1234-1234-1234-1234567890",
        "接口密钥，从接口平台方获取，使用在线接口时一定要设置正确。"
    ],
    "base_url": [
        "https://ark.cn-beijing.volces.com/api/v3",
        "请求地址，从接口平台方获取，使用在线接口时一定要设置正确。"
    ],
    "model_name": [
        "ep-20250212121212-abcde",
        "模型名称，从接口平台方获取，使用在线接口时一定要设置正确。"
    ],
    "count_threshold": [
        2,
        "出现次数阈值，出现次数低于此值的词语会被过滤掉，调低它可以抓取更多低频词语。"
    ],
    "request_timeout": [
        180,
        "网络请求超时时间，如果频繁出现 timeout 字样的网络错误，可以调大这个值。"
    ],
    "request_frequency_threshold": [
        64,
        "网络请求频率阈值，单位为 次/秒，值可以小于 1，如果频繁出现 429 代码的网络错误，可以调小这个值。",
        "使用 llama.cpp 运行的本地模型时，将根据 llama.cpp 的配置调整自动设置，无需手动调整这个值。",
        "使用 DeepSeek 等不限制并发数的在线接口时可以调大这个值。"
    ],
    <以下省略 ...>
}
```