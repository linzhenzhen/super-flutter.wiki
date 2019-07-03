# 准备工作

## 安装 Android Studio
Android Studio 是基于 IntelliJ IDEA 的、Google 官方的 Android 应用集成开发环境 (IDE)。

[Android Studio Download](https://developer.android.com/studio/index.html?hl=zh-cn)

Version 3.4.1 for Mac (1026 MB) 截止 2019-07-02

配置完成后，点击 **Create Virtual Device** 按钮创建一台 **Nexus 6P 模拟器**，至此 Android Studio 的安装配置工作就完成了。

`Tip`: 如果没接触过 andorid，建议百度一下如何创建模拟器。

## 安装 VSCode 或者 XCode
Visual Studio Code 是 Microsoft 推出的一个运行于 Mac OS X、Windows 和 Linux 之上的，针对于编写现代 Web 和云应用的跨平台源代码编辑器。

Xcode 是苹果公司官方的 iOS 和 macOS 应用集成开发环境 (IDE)。它的安装方式非常简单，直接在 macOS 系统的 App Store 搜索 Xcode，然后安装即可。

选以上其一配置完成后，打开 Terminal，输入命令 **open -a Simulator** 打开 iOS 模拟器，检查 **Hardware>Device**  菜单项中的设置，并试着在不同的模拟器之间做切换。

我用的是 VSCode Version 1.35.1 (1.35.1) 截止 2019-07-02

## 安装 Flutter

Flutter 源站在国内可能不太稳定，因此谷歌中国开发者社区（GDG）专门搭建了临时镜像，使得我们的 Flutter 命令行工具可以到该镜像站点下载所需资源。

> 1.配置镜像站点的环境变量。

对于 macOS 和 Linux 系统来说，通过文本编辑器，打开 **~/.bash_profile** 文件，在文件最后添加以下代码，来配置镜像站点的环境变量：

`export PUB_HOSTED_URL=https://pub.flutter-io.cn  `

`export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn`

对于 Windows 系统来说，我右键点击计算机图标，依次选择属性 –> 高级系统设置 –> 高级 –> 环境变量，新建用户变量 PUB_HOSTED_URL，其值为
https://pub.flutter-io.cn；随后新建 FLUTTER_STORAGE_BASE_URL，其值为 https://storage.flutter-io.cn，重启电脑即可完成配置。

`Tip`: 关注 Flutter 社区 [Using Flutter in China](https://flutter.dev/community/china)，获取最新可用镜像资源。

> 2.下载安装最新稳定版 Flutter SDK

[Flutter SDK Stable channel 官网下载地址](https://flutter.dev/docs/development/tools/sdk/releases?tab=macos)

Version 1.5+ 截止 2019-07-02

下载解压，移动至 ~/Documents 或者 C:\src\flutter 文件夹中，完成。

为了可以在命令行中执行 flutter，需要再次添加环境变量，编辑 **~/.bash_profile** 加入以下配置（macOS 与 Linux 系统）。

`export PATH=~/Documents/flutter/bin:$PATH`

`Tip`: 文件夹 flutter - examples 下是一些 flutter 的基本示例。

> 3.让环境变量生效需执行以下命令，否则会报错 command not found: flutter

`source ~/.bash_profile`

参考：[入门: 在macOS上搭建Flutter开发环境](cloud.bytedance.net/rocket/demand?project=483&biz=10000011&demandVersion=&demandVersionType=)

`Tip`: 重启 Terminal
