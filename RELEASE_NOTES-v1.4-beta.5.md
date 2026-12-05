# Kin 1.4-beta.5 · 修复通知栏小图标

## 修复：通知栏小图标显示旧图标

VPN 前台服务的通知小图标此前复用了 `ic_launcher_foreground`（一个 layer-list 包裹的彩色位图）。Android 通知栏 small icon 只取 alpha 通道做单色剪影染色，用 layer-list + 彩色位图经常渲染异常或显示缓存中的旧图标。

- 新增专用单色图标 `ic_stat_kin`（K 剪影，全 5 档 dpi：24/36/48/72/96dp）
- `KinVpnService.setSmallIcon()` 从 `ic_launcher_foreground` 改为 `ic_stat_kin`
- 通知栏现在正确显示新 K 标志

## 验证

- versionCode 41 / 1.4-beta.5
- 单元测试 304 项 0 失败
- release 签名证书与历史包完全一致（SHA-256 3d7be670…a55b8），可覆盖升级
- APK 资源表内已确认包含 `ic_stat_kin`
