# Windows 用户指南

##安装python (推荐python3)
* https://www.python.org/downloads/release/python-351/
* **安装时选择“ADD Python3.5 to PATH”**

## 安装
### 预编译EXE应用程序
TODO
### pip
TODO
### 从GitHub安装
1.下载
* 使用git，不推荐
* 直接下载[ZIP](https://github.com/zhangn1985/ykdl/archive/master.zip)包，并解压， 

2.安装
* 双击install.bat

3.更新
* git: git pull
* ZIP: 重新下载新的包，并安装

## 使用
1.打开“命令行窗口”
* 快捷键：win + R
* 输入 cmd，回车

2.使用ykdl, 在‘命令行窗口’内
* python -m ykdl -h 查看使用帮助
* python -m ykdl URL 下载视频
* python -m ykdl URL -p mpv 直接播放视频

##依赖安装

1.FFMPEG
* https://ffmpeg.zeranoe.com/builds/ 下载 static build
* 解压缩，把 bin/ 下面的文件复制到 c:/windows/system32/  为了让ykdl找到它。
* 注：如果你知道怎么修改windows 的PATH变量，可以把ffmpeg/bin 加入到PATH中，就不用复制到c:/windows/system32/

2.MPV 推荐播放器
* https://mpv.srsfckn.biz/ 根据机器类型下载
* 解压缩，把 mpv.com mpv.exe 复制到 c:/windows/system32/  为了让ykdl找到它。
* 注：如果你知道怎么修改windows 的PATH变量，可以把mpv 加入到PATH中，就不用复制到c:/windows/system32/
