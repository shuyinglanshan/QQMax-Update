# QQMax-Update

QQ Max 检查更新配置仓库，客户端请求 `update.json` 获取最新版本信息。

## update.json 字段说明
- `version`: 最新版本号（字符串，例如 `"3.0.6"`）
- `versionCode`: 保持 `0`（客户端按 `version` 名称比较版本新旧，避免动态构建版本号导致无法识别更新）
- `url`: 新版 APK 下载直链
- `notes`: 更新日志说明（显示在更新弹窗内）

## 客户端请求地址
`https://raw.githubusercontent.com/shuyinglanshan/QQMax-Update/main/update.json`
