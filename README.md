# Siri 大模型 · 小火箭模块镜像

上游：[SirilLM/siri-llm](https://github.com/SirilLM/siri-llm)（MIT）。

本仓库只做一件事：把上游 `Siri.LLM.shadowrocket.sgmodule` 里的 `raw.githubusercontent.com` 地址换成 `fastly.jsdelivr.net`，方便国内直连导入。功能与上游一致，不带任何密钥。

导入地址（小火箭 → 配置 → 模块 → +）：

```
https://fastly.jsdelivr.net/gh/Fanzy8/siri-llm-mirror@main/Siri.LLM.shadowrocket.sgmodule
```

上游更新后，本仓库需要重新同步（手动或脚本）。
