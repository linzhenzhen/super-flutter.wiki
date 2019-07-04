> 使用命令行调试 Flutter 不方便，所以这里选择配置更高效的 Android & iOS 开发环境。

Flutter 提供一个命令，来协助检测和提示需要集成安装的工程依赖，并给出相应的安装方法

`flutter doctor`

一般前端开发者提示"iOS 工具链"、Android Studio 工程这两项配置中的问题。如下是我执行后的提示，有小“x”的代表没有集成的检测。

`Doctor summary (to see all details, run flutter doctor -v):`

`[✓] Flutter (Channel stable, v1.5.4-hotfix.2, on Mac OS X 10.14.3 18D109, locale zh-Hans-CN)`
 
`[!] Android toolchain - develop for Android devices (Android SDK version 29.0.0)`

    `! Some Android licenses not accepted.  To resolve this, run: flutter doctor --android-licenses`

`[!] iOS toolchain - develop for iOS devices (Xcode 10.2.1)`

    `✗ libimobiledevice and ideviceinstaller are not installed. To install with Brew, run:`

        `brew update`

        `brew install --HEAD usbmuxd`

        `brew link usbmuxd`

        `brew install --HEAD libimobiledevice`

        `brew install ideviceinstaller`

    `✗ ios-deploy not installed. To install:`

        `brew install ios-deploy`

    `✗ Brew can be used to install tools for iOS device development.`

      `Download brew at https://brew.sh/.`

`[!] Android Studio (version 3.4)`

    `✗ Flutter plugin not installed; this adds Flutter specific functionality.`

    `✗ Dart plugin not installed; this adds Dart specific functionality.`

`[✓] VS Code (version 1.35.1)`

`[!] Connected device`

    `! No devices available`

根据以上提示，分别解决问题即可。

`Tip`: 尽量使用翻墙去安装，会经常失败。

> 介绍

其中，

* usbmuxd 是一个与 iOS 设备建立多路通信连接的 socket 守护进程，通过它，可以将 USB 通信抽象为 TCP 通信；

* libimobiledevice 是一个与 iOS 设备进行通信的跨平台协议库；

* ideviceinstaller 则是一个使用它们在 iOS 设备上管理 App 的工具。

安装了它们，Flutter 就可以进行 iOS 真机的开发调试～

> 开发工具的插件，Flutter 集成了 Dart

VSCode 搜索 Flutter 插件安装即可。

Android Studio 在 Preferences > Plugins 搜索 Flutter 安装重启应用即可。