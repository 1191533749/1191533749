<div align="center">
  <img src="assets/banner.svg" width="100%" alt="小鱼 · 1191533749" />
  <br/>
  <img src="assets/typing.svg" width="700" alt="status" />
  <br/><br/>

  <a href="https://yy.ytw.asia"><img src="https://img.shields.io/badge/官网-yy.ytw.asia-ff6a3d?style=flat-square&logo=googlechrome&logoColor=white" alt="官网" /></a>
  <a href="https://github.com/1191533749/youyou-music/releases/latest"><img src="https://img.shields.io/badge/Windows-悠悠音乐%20v0.6.0-ff6a3d?style=flat-square&logo=windows&logoColor=white" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/License-LGPL--3.0-3b82f6?style=flat-square" alt="License" />
  <a href="https://github.com/1191533749/youyou-music"><img src="assets/badges.svg" alt="悠悠音乐 · 数据卡片" /></a>
</div>

## 关于

小鱼，甘肃。独立开发，主要写 Windows 桌面端和 Node 服务端，也写过 PHP 和 Swift。

目前在维护悠悠音乐，一个 Windows 上的音乐客户端。

## 悠悠音乐

<img align="right" width="380" src="https://github.com/user-attachments/assets/82ffdf0d-0ae7-4402-b62c-ffa9dca49e4e" alt="悠悠音乐" />

Windows 端是 Electron 33 + React + TypeScript，播放交给 mpv；iOS 端是原生 SwiftUI + AVPlayer。账号是自己做的：邮箱验证码登录，收藏、歌单、昵称、头像多设备同步，网易云和 QQ 只当音源账号按需绑定。

播放器、歌单、专辑、歌手、每日推荐、私人漫游、桌面歌词、全屏播放页、一起听、下载、搜索联想、倍速，都在里面。Windows 端当前版本 v0.6.0。

iOS 端在同一个仓库的 `ios/` 目录：SwiftUI 原生实现，支持 iOS 16+，锁屏与控制中心媒体控制、十段均衡器音效、三种播放模式、下载（含封面歌词）；未签名 IPA 由 GitHub Actions 构建，官网和 Release 都能下载。当前版本 v5.2.1。

当初花时间比较多的几处：

- weapi 被限流时会返回 200 空体，所以同一个请求会改走 eapi
- 官方只给试听片段时，换源要求时长 ±5 秒、歌名归一化后相同、版本标记一致、歌手命中，四条都对了才换，不对就跳过，不播半截
- 音质按 mpv 报出来的真实码率显示，不按请求的档位显示
- 播放失败不跳下一首，原地换音源、换档位、换 CDN 主机重试
- 「一起听」的服务端也在仓库里，server 目录，零依赖 Node，带 TLS、连接口令和支付宝当面付
- 更新从自建镜像、GitHub、官网依次降级，便携版自替换

[![源码](https://img.shields.io/badge/源码-youyou--music-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/1191533749/youyou-music)
[![Windows](https://img.shields.io/badge/Windows-最新版-ff6a3d?style=flat-square&logo=windows&logoColor=white)](https://github.com/1191533749/youyou-music/releases/latest)
[![iOS](https://img.shields.io/badge/iOS-v5.2.1-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/1191533749/youyou-music/releases/tag/ios-5.2.1)
[![官网](https://img.shields.io/badge/官网-yy.ytw.asia-3b82f6?style=flat-square&logo=googlechrome&logoColor=white)](https://yy.ytw.asia)

## 技术栈

TypeScript · Electron · React · mpv · SwiftUI · Node.js · PHP · Python · nginx · MySQL · SQLite · Linux · GitHub Actions

## 数据

<div align="center">
  <img height="176" src="assets/stats.svg" alt="GitHub 数据" />
  <img height="176" src="assets/langs.svg" alt="主要语言" />
</div>

<div align="center">
  <img width="100%" src="assets/contrib.svg" alt="近一年贡献热力图" />
</div>

## 联系

- 官网：<https://yy.ytw.asia>
- 源码与发布：<https://github.com/1191533749/youyou-music>
- 微信公众号：

<img width="200" src="https://github.com/user-attachments/assets/a4dc29e5-69a5-4ab8-9f9a-cd88e053c154" alt="微信公众号" />
