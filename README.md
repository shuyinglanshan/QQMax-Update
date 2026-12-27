# QQMax-Update

QQ Max 检查更新配置仓库，客户端请求 `update.json` 获取最新版本信息。

## update.json 字段说明
- `version`: 最新版本号字符串，支持正式版与后缀版本，例如：
  - `"3.8.5"`（正式版）
  - `"3.8.5-fix1"`、`"3.8.5-fix2"`（修复补丁版，fixN 按数字递增比较：`3.8.5` < `3.8.5-fix1` < `3.8.5-fix2` < `3.8.5-fix10`）
  - 支持前缀 `v`（如 `"v3.8.5-fix1"` 会自动去掉 `v` 比较）
- `versionCode`: 保持 `0`（客户端按 `version` 比较新旧，避免动态构建版本号导致无法识别更新）
- `url`: 新版 APK 下载直链（必填）
- `notes`: 更新日志说明（显示在更新弹窗内，可用 `\n` 换行）

## 客户端请求地址
`https://raw.githubusercontent.com/shuyinglanshan/QQMax-Update/main/update.json`
