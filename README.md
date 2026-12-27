# QQMax-Update

QQ Max 版本更新与热补丁配置仓库（公开静态托管）。

## 1. 整包更新 `update.json`（OTA APK）
客户端「检查更新」拉取：`https://raw.githubusercontent.com/shuyinglanshan/QQMax-Update/main/update.json`

字段：
- `version`: 最新版本号字符串，支持 `3.8.5`、`3.8.5-fix1` 等（`fixN` 数字越大越新，`3.8.5` < `3.8.5-fix1`）
- `versionCode`: 保持 `0`
- `url`: APK 下载直链
- `notes`: 更新日志说明（`\n` 换行）

## 2. 热更新补丁 `hotpatch.json`（免重装热修复）
客户端后台自动定时拉取：`https://raw.githubusercontent.com/shuyinglanshan/QQMax-Update/main/hotpatch.json`

无补丁时：
```json
{ "checkAfter": 300, "patch": null }
```
有补丁时：
```json
{
  "checkAfter": 120,
  "patch": {
    "id": "hotfix_001",
    "version": 1,
    "api": 2,
    "minAppVersion": "3.0.5",
    "maxAppVersion": "3.9.9",
    "sha256": "<QHP1包文件的SHA256十六进制>",
    "url": "https://.../hotfix_001-v1.qhp 下载直链"
  }
}
```
强制卸载客户端当前热补丁（远程回滚）：把 `"patch"` 设为 `null`，并加入：
`"command": { "action": "unload" }` 或 `"revoke": true`。

补丁包使用 `QHP1` 二进制格式（`manifest.json` 经 RSA-SHA256 私钥签名 + 内含 `classes.dex` 的 SHA256 校验），需用构建机上的私钥签名生成。
