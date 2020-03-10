## 视频课程

### 主线课程
* **S1 第10章** [数的进制、字符及字符编码、字符串基本操作](https://www.bilibili.com/video/av75561581/)
* **S1 第11章** [课程练习：聊天机器人](https://www.bilibili.com/video/av76528595/)
* **S1-S2 幕间曲** [学习问卷反馈及一些思考](https://www.bilibili.com/video/av77348095/)
* **S2 第6章** [字符串数据](https://www.bilibili.com/video/av79265783/)

### 支线课程
* **新手必看** [第一讲 - 目录，文件和命令行](https://www.bilibili.com/video/av73373248)
* [第二讲 - Git 和 GitHub 简明入门](https://www.bilibili.com/video/av73411755)
* [第三讲 - Jupyter Lab 使用技巧（不定期更新）](https://www.bilibili.com/video/av74039311/)
* [第四讲 - Markdown](https://www.bilibili.com/video/av75225128/)
* [第五讲 - Visual Studio Code](https://www.bilibili.com/video/av81151637/)

### 你点我讲 On-Demand
* [移动应用开发之 iOS 篇（SwiftUI）](https://www.bilibili.com/video/av78502970)
* [人工智能和机器学习](https://www.bilibili.com/video/av83140710/)

**注**：应部分同学请求，视频课程也镜像到 YouTube，具体地址参见 [视频课程主页](https://github.com/neolee/pilot/wiki/Video-Lectures)

## 问卷

* 第一阶段的课程学习已告一段落的同学请抽空填写 [S1 学习调查问卷](https://neolee331233.typeform.com/to/NNFIXm)

## 常见问题：GitHub

### 如何在 Issues 中贴图？
答：拷贝图片，直接在输入框中粘贴；或者将图片文件拖到输入框中。输入框中会显示 “Uploading pic...”，等这句话变成 `<img src=...>` 的一串再提交。

### 如何同步最新版本的学习用书到我 fork 的仓库里？
答：打开你 fork 的那个 pilot-student 仓库，点击 Compare 按钮，并按照 [GitHub 官方指引](https://github.com/KirstieJane/STEMMRoleModels/wiki/Syncing-your-fork-to-the-original-repository-via-the-browser) 操作。完成后到你本地的学习用书目录下执行 `git pull` 即可。

## 常见问题：环境配置

**提示**：[配置指南](https://github.com/neolee/pilot/blob/master/x1-setup.md) 会不断更新以反映我们收集到的问题和环境的变化，遇到环境配置问题可以先访问该指南，从头尝试。

### 其他参考资料

* [blueeyezhy](https://github.com/blueeyezhy) 同学总结的 [Windows 下命令行界面的一些经验](https://press.one/files/322f2647c0bb7f85f214c109a35bd3ce744b6710083e64e1b38e19de107076e5)

### Windows 下遇到问题怎么办？
答：常规性的检查是在一个 PowerShell 命令行界面中依次执行如下的命令：
```powershell
$PSVersionTable.PSVersion.Major
$env:Path

scoop checkup
scoop update

which python
python -V
pip -V
pip list
```
如果自己无法解决，可以去开 [issue](https://github.com/neolee/pilot/issues) 来问，提问时附上上面检查的结果信息。

### 如何重装 Scoop？
答：依次运行以下命令：
```powershell
scoop uninstall scoop
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
iwr -useb get.scoop.sh | iex
```

如果上面第一句不成功，尝试另一个方案（假定你的 Scoop 安装在缺省位置）：
```powershell
cd
del .\scoop -Force
```

### 可不可以把 Scoop 装在我指定的目录下（比如别的盘下面）？
答：可以，具体可以参考[官方指南](https://github.com/lukesampson/scoop/wiki/Quick-Start)。

### scoop checkup 是干什么的？
答：这是 Scoop 的自检命令，一般按照其给出的建议做就好，比如在某些系统上它会建议你执行两个命令：
```powershell
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem' -Name 'LongPathsEnabled' -Value 1
scoop install innounp dark
```
尤其是第一行命令，在一些系统上是很多问题的根源，遇到问题可以试试先运行它。

### 如何重装 Homebrew？
答：依次运行以下命令：
```shell
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall)"
xcode-select --install
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew update && brew doctor
```

### 安装 JupyterLab 时发生网络错误（或者用 `pip install` 安装任何包出现网络错误）怎么办？
答：`pip` 从 PyPi 源下载和更新 Python 的第三方软件包，而国内有一些比较可靠地 PyPi 镜像源，比如清华的这个：

> https://mirror.tuna.tsinghua.edu.cn/help/pypi/

按里面的提示换用镜像源下载安装通常就没问题了。
