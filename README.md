# BlinkFlow 1.2.0 · Windows x64

在无限画布里用 LibTV、Google Flow 和豆包出图。可以在单个图片节点里生成，也可以按表格逐行批量生成，结果会保存到画布。

**[下载 BlinkFlow 1.2.0 便携版（约 374 MB）](https://github.com/MMY228/BlinkFlow/releases/download/v1.2.0/BlinkFlow-1.2.0-Windows-x64.zip)** · [所有发行版](https://github.com/MMY228/BlinkFlow/releases)

请下载附件 `BlinkFlow-1.2.0-Windows-x64.zip`。GitHub 自动生成的 Source code 压缩包只含仓库文档。

## 第一次运行

1. 将 ZIP 完整解压到可写的短路径，例如 `D:\Apps`。进入解压后的 `BlinkFlow` 文件夹，双击 `BlinkFlow.exe`。请保留所有随附文件。
2. 使用 LibTV 时，在图片节点或批量生成节点里选择 **LibTV MCP** 并授权。使用 Google Flow 或豆包时，在右侧网页渠道登录对应账号。若网页组件无法启动，请检查 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 选择图片模型，填写提示词并生成。批量任务建议先试两行。提示词和参考图会发送给所选平台，生成可能消耗该平台的额度。

## 从旧便携版升级

请正常退出旧版，先备份程序旁的 `BlinkFlowData`。将新版解压到单独的空目录，把原有 `BlinkFlowData` 完整复制到新版 `BlinkFlow.exe` 旁，再启动新版。请保留旧版和备份，直到确认画布、素材与设置完整。同一时间只运行一个版本。

## 1.2.0 更新记录

- **LibTV** 支持普通和批量图片节点，复用云端项目。参考图与输出节点按任务区分，解决重名问题。并发数跟随面板设置，按任务定位原图并保存到画布。
- **Google Flow** 复用绑定的项目，按节点选择的比例生成，并获取原图。
- **豆包** 保留普通出图、批量共用对话和发送图片到右侧网页的功能。

如果 LibTV 已提交但尚未返图，请保留原节点和参数，使用“重试”或“重试未完成行”查询。提交结果不明时，先核对平台记录，避免重复扣费。

## 文件校验

SHA-256

```text
B3C29F6AD3E908581CBBE515FE372CC5F78A176C03203094D89B81CBC24EB2F9
```

便携包不含个人项目、账号、密钥或生成额度。分享时请发送下载链接，避免转发自己已使用的程序目录。

此发行版基于 BlinkFlow / Infinite Canvas 0.20.97 修改。原作者和第三方许可随程序保留，详见包内的使用说明和各组件许可文件。本仓库用于成品发布和使用说明。
