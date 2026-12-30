# Tyranor Web · iOS 移植原型 0.1

这是本地的非官方移植工程，尚未在 Xcode 编译或实机运行。ZIP 是源码，不能直接自签。可在 Actions 中运行 Build unsigned iOS IPA，成功后下载 Tyranor-iOS-unsigned 并解压。

## 范围

用 SwiftUI 重写文件夹选择、复制入库、游戏列表、入口识别和启动。使用 WKWebView 及 tygame 自定义协议读取本机游戏资源，按游戏文件夹名称区分主机名，提供字节范围读取。首版仅尝试运行自带 index.html 的网页导出游戏。识别 Tyrano、RPG Maker MV/MZ 和普通 HTML5，不代表每个游戏都能运行。游戏库不显示不含入口的文件夹。

未实现 Android 原生模块、EXE、ASAR 解包、NW.js/Node 插件、BGI、KiriKiri、Ren'Py、ONS、存档镜像或云同步。不能用此版本直接启动《素晴日》PC 版。自定义协议下，WebKit 的存储、跨域请求、音视频解码和自动播放仍需真机验证。应用限制外部跳转并设置资源策略，只导入可信离线游戏。不要依赖本原型保存唯一一份进度。

## 以后拿到 Mac 时

1. 将完整 ZIP 解压至 Mac 本地。使用装有 iOS SDK 的 Xcode 16 或更新版本，打开 Tyranor.xcodeproj，选择 Tyranor 和 iOS 16 以上模拟器，按 ⌘R。首次打开如果未选中目标，使用 Product → Scheme → Manage Schemes 自动创建。
2. 生成待自签 IPA 时，在工程目录的终端执行 bash build.sh。构建成功会得到 build/Tyranor-unsigned.ipa。脚本只打包 arm64 真机目标，不包含证书或描述文件。未签名 IPA 仍需个人签名才能装机。
3. 直接通过 Xcode 装机时，在 Signing & Capabilities 选择自己的 Team，换成唯一的 Bundle Identifier，选择连接的 iPhone 运行。不要把账号密码或签名私钥放进源码包。

## 验收

先运行内置示例，点下一句，退出后重新进入核对页码。重启应用再测一次。再将 Demo 文件夹复制到 iPhone 的「文件」并重命名，从游戏库导入，核对两份进度是否独立。检查横竖屏、重复导入提示和关闭返回。游戏副本位于应用 Documents/Games；移除副本不会自动清除 WebKit 数据。实际游戏先测试标题、文本、图片、音频和存读档。若文件来自云盘，请先完整下载到本地。

在 Windows 或 Mac 安装 Node 后运行 node verify.cjs 可复查工程引用、长脚本补丁和模拟存储的示例逻辑。此测试不执行 Swift 或 WebKit。

## 来源

上游 https://github.com/SIRENA-Core/Tyranor-Next ，提交 e9120e9660742c681d57307f7069a7232e5e7bc6。参考 engine/src/main/java/com/core/tyrano/TyranoActivity.kt 的目录查找与脚本追加逻辑。App/__tyrano_tag_patch.js 原样来自 engine/src/main/assets/，只在加载 tyrano/plugins/kag/kag.tag.js 时按开关追加。iOS 宿主、示例与打包脚本为本次新增，按 GPLv3 提供，见 LICENSE。未包含商业游戏文件。

