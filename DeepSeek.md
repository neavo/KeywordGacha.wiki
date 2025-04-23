## 获取接口
- 打开 [DeepSeek 开放平台](https://platform.deepseek.com)，注册账号，完成认证并充值；
- 打开 [API Keys 页面](https://platform.deepseek.com/api_keys)，生成一个Key并复制保存，Key 的名字可以随便写；

## 设置应用
- 用文本编辑器打开 `config.json` 文件，然后：
  - 将 `no_key_required` 替换为前面生成的 `API Key`
  - 将 `http://localhost:8080/v1` 替换为 `https://api.deepseek.com`
  - 将 `no_name_required` 替换为 `deepseek-chat`
  - 将 `request_frequency_threshold` 下面的数值修改为 `32`
- 修改完后，你的 `config.json` 文件中的内容看起来应该与下面的示例相似，这就完成设置了。