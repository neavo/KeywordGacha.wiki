## 获取接口
- 打开 [火山引擎](https://volcengine.com/L/F_0BpH2NHyg)，注册账号，完成认证；
- 打开 [API Key 管理](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) 页面
  - 点击 `创建 API Key` 按钮，输入一个名称并点击按钮确认
  - 返回 `API Key` 列表后，点击 `小眼睛图标` 取消隐藏，然后复制密钥
- 打开 [开通管理](https://console.volcengine.com/ark/region:ark+cn-beijing/openManagement) 页面
  - 在模型列表中找到 `DeepSeek-V3` 并开通
  - 也可以直接在页面右上角点击 `一键开通所有模型`

## 设置应用
- 用文本编辑器打开 `config.json` 文件，然后：
  - 将 `no_key_required` 替换为前面生成的 `密钥`
  - 将 `http://localhost:8080/v1` 替换为 `https://ark.cn-beijing.volces.com/api/v3`
  - 将 `no_name_required` 替换为 `deepseek-v3-250324`
  - 将 `request_frequency_threshold` 下面的数值修改为 `32`