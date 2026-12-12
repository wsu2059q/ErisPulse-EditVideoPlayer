# 更新日志

## [1.2.1] - 2026-12-12

### 变更

- 声明 `min_sdk_version = "2.10.0"` 并完成地板定稿：HTTP 路由注册与 `adapter.on` 均为 2.10.0 基线 API（Depends 来自 fastapi）。ErisPulse 低于该版本时加载期报错并跳过本模块。
- 新增文件上传限制，增强视频播放功能。
