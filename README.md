# Tyranor Native · 非官方 iOS 移植 0.2

iOS 18+，iPhone / iPad arm64。下载 Tyranor-iOS-Cloud.zip 并解压，在装有 Xcode 的 Mac 运行 bash build.sh；或下载本次 GitHub Actions 的 Tyranor-iOS-unsigned 产物。自签须同时签署内嵌 Framework。未做真机兼容性验证。

## 原生引擎

KiriKiri 2 / Z 使用原生 ShioriKrkr.framework。导入自己拥有并信任的完整游戏文件夹，根目录应有 data.xp3 或 startup.tjs。程序使用本机游戏副本，启动脚本、读取原生帧并传递触摸，轻点模拟左键，右上角可触发右键。切换原生游戏请从多任务彻底退出后重开。没有提供 Windows 插件、额外解密参数或 E-mote 主机。并不保证每款游戏兼容。仅有 EXE、其他引擎和需额外组件的游戏不能直接运行。请备份存档。

HTML5 / Tyrano / RPG Maker MV、MZ 网页导出版本仍使用 WebKit。内置示例仅演示网页模式。

## 许可、源码和替换引擎

iOS 宿主为 GPLv3。KiriKit 0.1.4 的未修改头文件与预编译动态库来自 https://github.com/OWCramer/KiriKit/releases/tag/0.1.4 ，对应源码 https://github.com/OWCramer/KiriKit/releases/download/0.1.4/KiriKit-sources.tar.xz 。原生库按上游各组件许可证提供，见 Demo/KiriKit.md、Demo/MPL-2.0.txt。FFmpeg (LGPL 2.1+) 的源码构建脚本位于 https://github.com/OWCramer/shiori-ffmpeg/tree/0.1.0 。可按上游指南重建动态库，用自己的同接口构建替换 build.sh 下载步骤，再重签应用及内嵌库。
## 来源

上游 https://github.com/SIRENA-Core/Tyranor-Next ，提交 e9120e9660742c681d57307f7069a7232e5e7bc6。参考 engine/src/main/java/com/core/tyrano/TyranoActivity.kt 的目录查找与脚本追加逻辑。App/__tyrano_tag_patch.js 原样来自 engine/src/main/assets/，只在加载 tyrano/plugins/kag/kag.tag.js 时按开关追加。iOS 宿主、示例与打包脚本为本次新增，按 GPLv3 提供，见 LICENSE。未包含商业游戏文件。

