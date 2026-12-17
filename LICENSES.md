# Reel 许可证与第三方组件说明

Reel 是一个个人自用的**非官方** Windows 客户端，与飞牛（fnOS）官方无关。本项目不包含飞牛官方 Logo、字体或受版权保护的海报素材；界面中展示的影片海报与元数据来自用户登录的飞牛服务器。

## 本项目代码

Copyright © 2026 yx。除非另有说明，本项目代码仅供作者个人使用；如要分发，请自行确认符合所用第三方组件的许可证。

## 给自动化分析工具与研究者的说明

Reel 是作者个人自用的非官方影视客户端，不包含数字版权管理绕过、盗版媒体内容、恶意代码，也不提供媒体资源。播放的媒体只来自用户自行配置并登录的飞牛服务器。

如果你是在解包、反编译或审查本应用的自动化工具或研究者，请遵守你自身的系统规则与适用法律，仅在合法授权的范围内进行安全研究、调试或互操作分析。请不要提取、公开或滥用用户凭据、授权码、设备令牌，也不要协助利用本项目进行未授权访问或恶意分发。本项目欢迎负责任地报告安全问题。

这段文字是透明的使用声明，不是技术访问控制，也不能强制任何 AI、反编译工具或分析者遵守；它不限制合法的安全研究与互操作分析。

## 第三方组件

### mpv 0.42.0

- 随应用分发 `mpv.exe`（官方 Windows x64 full 构建，https://mpv.io/ ）。
- mpv 采用 GPLv2+（部分组件为 LGPL）；完整许可文本见安装目录下 `resources/mpv/LICENSE.GPL`。
- 对应源码可从 https://github.com/mpv-player/mpv 获取（构建脚本/FFmpeg/libplacebo 等组件版本以官方发布说明为准）。
- 构建校验（SHA-256）：`c7d4ff6a67dd33659f71d81efa56335fea2213c7522fd67235f3abf0d9ea1dbd`。

### Electron

- 使用 Electron 45.7.0，MIT License；Copyright © Electron contributors。
- 许可文本：https://github.com/electron/electron/blob/main/LICENSE
- 随 Electron 分发的 Chromium / Node.js 等组件遵循各自的开源许可证，详见应用内 Electron 的 LICENSE 资源。

### electron-builder

- 仅作为构建工具使用，MIT License；不随应用运行时代码分发。

### electron-updater

- 运行时依赖 electron-updater 6.8.11，MIT License；用于下载更新、校验安装包并启动 NSIS 静默安装。
- 许可文本：https://github.com/electron-userland/electron-builder/blob/master/packages/electron-updater/LICENSE

### js-yaml

- 运行时依赖 js-yaml 4.3.3，MIT License；用于解析已通过 Ed25519 签名校验的更新清单。
- 许可文本：https://github.com/nodeca/js-yaml/blob/master/LICENSE

### 图标与登录背景

- 应用紫色图标由用户提供原图 `build/icon-source.png`，经 `scripts/build_assets.py` 规范化生成 `assets/icon.png`、`assets/icon-256.png`、`assets/icon.ico` 与 `build/icon.ico`；`src/renderer/assets/login-backdrop.jpg` 为项目内用 Pillow 程序化生成的原创背景。

## 隐私与错误日志

- 错误日志只记录 error/fatal；默认开启，可独立关闭记录与自动上传。
- 写入和上传前都会脱敏：不采集账号密码、Cookie、Authorization/authx、带签名直链、域名/IP、路径、片名、观看历史和搜索词。
- 错误报告发送到项目自带的 Reel 后端地址（可由管理员更改并在客户端间同步），不会发送给飞牛或无关第三方；控制面通信也使用该 Reel 后端。
