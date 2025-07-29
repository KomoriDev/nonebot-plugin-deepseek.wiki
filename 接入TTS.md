## 接入TTS

本插件支持接入 GPT-Sovits 作为文本转语音方案。

## 本地安装

进入 [GPT-SoVITS推理特化包](https://www.modelscope.cn/models/aihobbyist/GPT-SoVITS-Inference/files) 下载，一键启动`gsvi.bat`即可

### 更多模型

可以访问 [AI Hobbyist 资源库](https://res.acgnai.top/tts) 下载更多模型 或 参考相关教程自行训练

下载的模型放到整合包的 `models` 目录下即可


## 接入在线接口

AI Hobbyist 官方提供了在线推理接口

~~文档落笔时恰逢在线推理迁移服务器~~ 

请注意文档的时效性，请于下方访问获取：

如有需要请访问 [AI Hobbyist 站点导航](https://ai-lab.top/nav/) 获取最新的在线推理接口


## 修改插件配置


> [!NOTE]
>
> TTS 相关配置均以 `deepseek_tts__` 开头，请注意甄别

在项目的配置文件中添加下表中配置

|            配置项             | 必填 | 默认值 |                                                                                    说明                                                                                     |
| :---------------------------: | :--: | :----: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|   deepseek_tts\_\_base_url    |  否  |   无   |                                                                                 TTS API Url                                                                                 |
| deepseek_tts\_\_enable_models |  否  | False  | 启用的 TTS 模型 [配置说明](https://github.com/KomoriDev/nonebot-plugin-deepseek/wiki/%E6%8E%A5%E5%85%A5TTS#%E8%87%AA%E5%AE%9A%E4%B9%89%E6%A8%A1%E5%9E%8B%E5%8F%82%E6%95%B0) |
|    deepseek_tts\_\_dl_url     |  否  |   无   |                                                                           接口返回的音频下载链接                                                                            |
| deepseek_tts\_\_access_token  |  否  |   无   |                                                               推理所需的校验 token，根据接口实际需要情况填写                                                                |
|    deepseek_tts\_\_timeout    |  否  |   60   |                                                                            请求超时时间，单位秒                                                                             |


```bash
    deepseek_tts__base_url = ""
    deepseek_tts__enable_models = true
```

以上是启用 TTS 功能所需的最小配置

开启后会向接口~~即deepseek_tts__base_url~~获取接口支持的模型列表。

如果使用的是非本地接口，可能需要额外配置以下配置项

```bash
    deepseek_tts__access_token = ""  # 如果接口需要token认证
    deepseek_tts__dl_url = "https://api_host:port" # 如果接口返回的音频下载链接无效，需自定义合理的返回链接
```


### 自定义模型参数

如果需要自定义一些模型参数，比如语速，情绪等等，需要修改 `deepseek_tts__enable_models`

此时 `deepseek_tts__enable_models` 为 [CustomTTS](https://github.com/KomoriDev/nonebot-plugin-deepseek/blob/1573256a5cec5d31dea8f5cf2e4bef6630bd6316/nonebot_plugin_deepseek/config.py#L204-L246) 结构的字典

配置示例：

- `env版本`

  ```diff
  deepseek_tts__base_url = "http://127.0.0.1:9000"
  deepseek_tts__enable_models ='
  [
    {
      "name": "自定义预设名称",
      "model_name": "明日方舟-中文-刻俄柏",    <-- 此处对于接口所有的模型名
  +   "emotion": "默认",   <-- 参考情感，此处向下为可选参数
  +   "temperature": 0.95,   <-- 语温
  +   "speed_facter": 0.85   <-- 语速
    },
    {
      "name": "谜语牢猫",
      "model_name": "明日方舟-日语-凯尔希",
      "emotion": "默认",
      "speed_facter": 0.95
    }
  ]
  '
  ```

- `yaml版本`

  ```yaml
  
  deepseek_tts:
  
    enable_models:     
      - name: "心海"
        model_name: "原神-中文-珊瑚宫心海_ZH"
        emotion: "默认"
        speed_facter: 0.95
      - name: "日语凯尔希"
        model_name: "明日方舟-日语-凯尔希"
        prompt_text_lang: "日语"
        emotion: "默认"
        speed_facter: 0.9

    base_url: "https://gsv2p.acgnai.top"
    access_token: "xxxxxxxxxx"
  ```


#### 参数详解

- `name`: 预设名称（必填）

- `model_name`: 模型名称（必填）

- `emotion`: 参考情感

- `temperature`: 语言温度，介于 0.01 到 1 之间

- `speed_facter`: 语速，介于 0.01 到 2 之间

- `prompt_text_lang`: 参考音频的语言种类

- `--- ↓ 我是可爱的分割线  ^⦁᎑-^ ੭ | 下方供调参大神参考 ↓ ---`

- `text_lang`: 文本语言(默认为多语言混合)

- `top_p`: 累计概率采样

- `top_k`: 前k个采样（Top-k）

- `text_split_method`: 切分方法，以接口支持方式为准

- `batch_size`: 批量大小

- `batch_threshold`: 批处理阈值

- `split_bucket`: 启用数据分桶

- `parallel_infer`: 启用并行推理

- `repetition_penalty`: 重复惩罚，介于 0 到 2 之间

- `if_sr`: 是否启用超分（仅v3/v4模型支持）

- `sample_steps`: 采样步数


## 使用 TTS

### 单次使用

```bash
/deepseek --use-tts [内容]
```

### 多轮会话

```bash
/deepseek --with-context --use-tts  [内容]
```

快捷指令：`/多轮语音对话`

### 切换 TTS 模型

```bash
/deepseek tts --set-default 明日方舟-中文-刻俄柏
```

快捷指令：`/设置默认TTS模型`

### TTS 模型列表

```bash
/deepseek tts --list
```

快捷指令：`/TTS模型列表`

## 更新模型列表

> [!NOTE]
>
> 插件在第一次启用 TTS 功能时将会向接口获取可用模型列表并保存，并不会在每次启动时更新模型列表。
>
> 因此，如果你的 TTS 接口模型有更新，或者你更换了不同的 TTS 接口等情况，则需要手动更新模型列表。

插件提供了相应的命令行工具

```bash
nb deepseek tts update
```

在终端中执行上述指令即可向配置中的TTS API Url同步模型列表