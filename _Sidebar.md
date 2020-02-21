ClassicUO基于.net 框架4.7。所以32位系统，未安装.net 4.7及以上版本的电脑无法运行。

### Windows
1. 确认已安装.net 框架4.7（win10已自带），未安装的可以到微软官网下载安装：https://dotnet.microsoft.com/download/dotnet-framework/net47
2. 安装UO客户端。根据你所要登录的站点的需求，下载对应的客户端。
3. 解压缩ClassicUO至单独的目录。（可以直接解压缩到UO客户端目录，但不推荐。）
4. 修改ClassicUO目录中的settings.json文件（用记事本打开即可）。如果没有该文件，直接运行ClassicUO.exe，会自动生成一个。只需要修改或填写其中带有中文注释的项：
- "ip（地址）"：你要登录的站点ip
- "port（端口）"：该站点端口
- "ultimaonlinedirectory（UO目录）"：你UO客户端安装的目录
- "clientversion（客户端版本）"：你的UO客户端的版本。这个一定要填对，否则可能出现图像破损，甚至非法跳出游戏。如果不知道，可以运行UO客户端一次，上面会有显示。
- "cliloc（语言文件）"：客户端版本的语言文件，这个决定游戏里大部分文字的语言。比如装备属性、技能提示等文字。建议填"Cliloc.cht"。
- "plugins（插件）"：这里填写RA插件的路径名和执行文件。插件放置在/data/plugins文件夹下，比如你的RA放在/CUO目录/data/plugins//Assistant/里，那么这里就填"./Assistant/Razor.exe"，前面的不用填。
其余的各项均不用管。
5. 运行ClassicUO.exe即可登录游戏。

### Mac OS
1. 安装Homebrew：打开终端，输入`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`然后就是按步骤提示完成安装。
2. 安装Mono：终端输入`brew install mono`，按引导完成安装。
如果你有安装VS for Mac，那么以上两步可以省去，直接到Mono官网下载安装Mono for mac即可：https://www.mono-project.com/
3. 解压安装ClassicUO，同Windows
4. 修改设置文件，同Windows
5. 打开终端，直接将目录里的ClassicUO-mono.sh文件拖到终端窗口，然后按下回车。

### Linux
用Linux不用教。。。
和Mac OS差不多。安装Mono，然后运行即可。
