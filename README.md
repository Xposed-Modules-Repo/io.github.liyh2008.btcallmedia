# 蓝牙通话媒体保音量

<img src="docs/logo.svg" width="108" alt="蓝牙通话媒体保音量 Logo">

在蓝牙通话期间减少 Android 对媒体音量的自动压低。需要支持 Legacy Xposed API 的 LSPosed。

**测试适配 Android 12 及以上（API 31+）。Android 12 以下暂未测试，当前 APK 的最低安装版本为 Android 12。**

## 真机测试结果

| 安卓设备与耳机的 LE Audio 支持情况 | 通话期间的实测结果 |
| --- | --- |
| 双方都支持并使用 LE Audio | 音乐保持立体声，通话音频正常。 |
| 任意一端不支持 LE Audio，或两端均不支持 | 音量同步正常，立体声不生效。 |

## 0.2.0 通话诊断

诊断页面和一键复制报告已通过真机验证。连接耳机并发起通话后，打开模块刷新诊断，即可查看挂钩状态、路由与处理结果。

## 安装

1. 下载并安装 [Release 中的 APK](https://github.com/Xposed-Modules-Repo/io.github.liyh2008.btcallmedia/releases/latest)。
2. 在 LSPosed 启用模块，只勾选「系统框架」（System Framework），然后重启。

源码、构建方式与问题反馈请见 [BluetoothCallMedia](https://github.com/LiYH2008/BluetoothCallMedia)。
