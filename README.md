# Tyranor iOS 0.4 多引擎实验版
最低 iOS 26.0，需为主程序和所有内嵌框架重新签名。沿用 0.3 的应用标识，更新安装前备份 Games 目录。
## 使用 ONS
导入已解压的单款游戏目录，保留 0.txt、00.txt 或 nscript.dat、字体和所有素材的相对位置。单独的 arc.nsa 不能启动。游戏库中点击 ONScripter 条目启动。右上角菜单可发送右键或返回游戏库。请先使用游戏内存档。存档目录为 Games/游戏名/saves。脚本编码自动识别。仅运行可信内容。
## ONS 来源与许可
使用 [Mikage Next 0.2.0](https://github.com/Mikage-Next/Mikage-Next/releases/tag/v0.2.0) 的 ONSRuntime、SDL3 和 FFmpeg 发行框架，SHA256 见 build.sh。对应 [ONScripter Yuri 源码及头文件](https://github.com/Mikage-Next/OnscripterYuri/tree/807ab571e4fc491f91c44d10efd02e3926755810) 和 [构建脚本、子模块及第三方许可](https://github.com/Mikage-Next/Mikage-Next/tree/v0.2.0)。原许可随包保存在 ONSLicenses 和框架内。可在重新签名前替换同接口框架。不含商业游戏。
## 其他引擎与构建说明
非官方独立 iOS 宿主。需要 iOS 26、arm64。保留旧版 WebKit 导入和 Tyrano 长脚本补丁。目标为从本地目录启动 KiriKiri、Artemis、Siglus、Luca、CatSystem2 与 Ren’Py。并非 Android 全功能版，编译通过不代表任意游戏都能启动。没有附带游戏、账户或签名。

下载并解压 Tyranor-iOS-Cloud.zip，在安装 Xcode 26.6、XcodeGen 的全新工作目录运行 bash build.sh。GitHub Actions 成功后下载 Tyranor-iOS-unsigned 并解压。请同时重签所有内嵌框架。失败请参看构建日志。

选择自己拥有的可信游戏完整文件夹，建议一次仅选一款。脚本将直接运行。原生游戏按 Games/游戏名/base、patch、saves 分开存放，请备份整个目录，卸载将移除本地数据。切换部分引擎须从多任务中彻底退出。显示的时长按启动至关闭期间整分钟累计，含后台时间，应用被系统结束时不计。WebKit 存储需另行备份。不支持任意 EXE、Android APK 模块或额外授权插件。

## 构建来源与许可
新增 iOS 游戏库、网页宿主和适配脚本按 GPLv3，见 LICENSE。Tyrano 补丁来自 https://github.com/SIRENA-Core/Tyranor-Next/tree/e9120e9660742c681d57307f7069a7232e5e7bc6 。原生运行时来自 https://github.com/OWCramer/shiori/tree/521fc8180c7c424a55f3af67351d20c558add7e8 ，按 MPL 2.0 和上游第三方许可使用。adapt.py 修改入口、资源、构建标识和新系统接口，完整变更可用脚本重建。保留上游署名和依赖许可，见 MPL-2.0.txt、上游 README、App/Resources/Acknowledgements、Scripts/Package.resolved、Scripts/build-renpy-runtimes.sh。FFmpeg 的重新链接方式见上游 README。与 Shiori、Tyranor-Next 官方团队无隶属关系。

