# Windows 用户指南

##安装python (推荐python3)
* https://www.python.org/downloads/release/python-351/
* **安装时选择“ADD Python3.5 to PATH”**

## 安装
### 预编译EXE应用程序
[release](https://github.com/zhangn1985/ykdl/releases) 页面上有预编译的独立EXE应用程序。

请下载ykdl-VERSION-full.zip (64bit) 或ykdl_win32-VERSION-full.zip (32bit). 其中内置FFMPEG和MPV等依赖程序。

### pip

`pip install ykdl`

`pip install --upgrade ykdl`

### 从GitHub安装

1.下载
* 使用git，不推荐
* 直接下载[ZIP](https://github.com/zhangn1985/ykdl/archive/master.zip)包，并解压， 

2.安装
* `python setup.py`

3.更新
* git: git pull， 并安装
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

##FQA

1, 出现：``UnicodeEncodeError: 'gbk' codec can't encode character '\u2764' in position 29:`` 怎么办？

     这个其实是windows CMD命令行窗口的问题，出现了这个问题需要使用命令：`chcp 65001` 来解决。

     即使这样，也不能保证输出不乱码。

     以下是实验结果

     | OS  | defualt  | chcp 65001  |
     | --  | -------  | ----------  |
     | XP 中文版，py3.4  | 无错误，不乱码  | 无错误，显示乱码，下载正常  |
     | win 8.1 英文版, py3.4  | 有错误  | 无错误，显示乱码，下载正常  |
