本页将为用户展示如何启动LuckyCI客户端,在服务器端安装Service服务,以及相关运行环境如何配置

### 运行环境的配置

1. Cordova项目:  
需要有完整的Cordova运行环境,而且在使用LuckyCI添加项目之前,项目需要使用编译器编译或者在根目录使用CLI命令行  
`cordova platform add android/ios/windows`
2. AndroidStudio项目:  
需要有完整的Android运行环境,而且运行LuckyCI的Android环境需要与项目相匹配的Android平台版本号  
`可以在Android SDK 安装路径中打开Android SDK Manager进行安装,推荐安装完整的版本平台`
3. .Net项目:  
本地需要有Msbuild.exe,用户可以查看路径C:\Windows\Microsoft.NET\Framework(根据机器可能不同)来查看Framework版本号以及对应的Msbuild.exe是否存在。

### 开始使用

下载项目zip或者通过checkout url来检出项目,用户可以使用LuckyCI提供的编译好的可执行程序运行,也可通过.Net编译工具来打开使用
  
1. 使用Windows客户端:  
在项目文件根目录在路径\Project\LuckyCI\bin\Debug中找到LuckyCI.exe打开使用。
2. 使用Service服务:  
在项目文件根目录在路径Project\LuckyCIService\bin\Debug中找到LuckyCIService.exe,获取它的完整路径  
`cd C:\Windows\Microsoft.NET\Framework\v4.0.30319`  
`InstallUtil.exe C:\LuckyCI\Project\LuckyCIService\bin\Debug\LuckyCIService.exe`  
`pause`  
将上述代码保存为.bat文件运行(路径以本地电脑为准),即刻安装Service。  
  
`sc delete LuckyCIService`  
`pause`  
将上述代码保存为.bat文件运行(需要管理员权限),即刻卸载Service。