# BlinkFlow 1.1.0 · Windows x64

在无限画布中使用豆包出图，按表格逐行批量生成，或把已有图片发到右侧豆包对话。

**[下载 BlinkFlow 1.1.0 便携版（约 374 MB）](https://github.com/MMY228/BlinkFlow/releases/download/v1.1.0/BlinkFlow-1.1.0-Windows-x64.zip)** · [所有发行版](https://github.com/MMY228/BlinkFlow/releases)

请从 Releases 下载文件名为 `BlinkFlow-1.1.0-Windows-x64.zip` 的附件。GitHub 自动生成的 Source code 压缩包只含仓库文档。

## 第一次运行

1. 完整解压到可写的短路径，例如 `D:\Apps`。进入解压后的 `BlinkFlow` 文件夹，双击 `BlinkFlow.exe`。请保留所有随附文件。
2. 在画布右侧选择豆包，登录自己的账号。若网页组件无法启动，请检查 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 在图片节点选择豆包模型，填写提示词并生成。批量任务建议先试两行，再扩大批次。

同一时间只运行一个版本。项目、素材和设置保存在程序旁的 `BlinkFlowData`。升级前请正常退出并保留这份数据。给他人分享时请转发下载链接，避免把自己用过的文件夹一起发出。

## 1.1.0 更新记录

- 普通图片节点可以提交豆包生图任务，完成后回填画布。
- 批量出图支持同批次共用对话，逐行生成。修复窄输入栏中模型与比例收进“更多”后，后续行找不到控件的问题。
- 发送到右侧豆包网页时，确认新增附件预览再提示成功。发送内容前可在网页自行检查附件。

本轮用户验收覆盖以上三项。联网生成会向所选平台提交提示词和所用参考图，需使用自己的账号并遵守平台规则。下载包不含账号、密钥或生成额度。

## 文件校验

SHA-256

```text
CFA40638E53C65F43A4FE46B93E763750B86D7A5885EC42E22D0E252DFDEED77
```

此发行版基于 BlinkFlow / Infinite Canvas 0.20.97 修改。原作者和第三方许可随程序保留，详见包内的使用说明和各组件许可文件。本仓库用于成品发布和使用说明。
