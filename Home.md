# YoukuDownLoader general help

## 简介

* 基本结构

    YoukuDownLoader分为两个部分

    1， pure python library ykdl module: `<PATH>/ykdl`

    2,  可执行文件: `bin/ykdl.py`



## 安装和升级

此处有2种方法

* 通过 pip

    本项目已经在pip上注册，可以通过pip安装。

    `pip install ykdl`   <-- python2/默认的python

    `pip3 install ykdl`  <-- python3

    升级只需要加一个`--upgrade`参数。

    通常Linux用户需要加一个 `--user`参数，这样就不要`sudo`权限

    不加`--user`则是安装在系统位置

* 直接下载源代码包：

     直接下载 [ZIP](https://github.com/zhangn1985/ykdl/archive/master.zip)

     通过git: git clone https://github.com/zhangn1985/ykdl.git

     可选步骤：

     `python setup.py install` 安装到系统。

## 使用

* 安装之后的文件分布：

    ykdl module 安装在`PYTHON_LIBRARY_PATH/site-packages`,

    例如：

     `/usr/lib/python3/site-packages/ykdl/`

     `~/.local/lib/python3/site-packages/ykdl`

    `c:\python34\Lib\site-packages\ykdl\`   <--python35的位置不一样

    可执行文件: 通过setup.py/pip安装的，会由distutils 将源码中的`bin/ykdl.py`拷贝到系统目录。

    `c:\python34\Scripts\ykdl.py`  <--python35的位置不一样。可以在 `cmd` 窗口中直接输入 `ykdl` 执行

     `/usr/bin/ykdl.py` 或 `~/.local/bin/ykdl.py` <--Linux



* 使用帮助
```
usage: ykdl [-h] [-l] [-i] [-j] [-m] [-F FORMAT] [-o OUTPUT_DIR] [-p PLAYER]
            [-s START] [--proxy PROXY] [-t TIMEOUT]
            video_urls [video_urls ...]

YouKuDownLoader(ykdl 1.1.1.2), a video downloader. Forked form you-get
0.3.34@soimort

positional arguments:
  video_urls            video urls

optional arguments:
  -h, --help            show this help message and exit
  -l, --playlist        Download as a playlist. 把输入的URL视为一个播放列表
  -i, --info            Display the information of videos without downloading. 显示视频URL的信息，并退出
  -j, --json            Display info in json format. 以Json格式显示信息。
  -F FORMAT, --format FORMAT
                        Video format code.  指定视频的格式。参数通常是 TD, HD, SD. 默认最高清晰度。具体请看 -i 的输出。
  -o OUTPUT_DIR, --output-dir OUTPUT_DIR
                        Set the output directory for downloaded videos. 设置下载目录。
  -p PLAYER, --player PLAYER
                        Directly play the video with PLAYER like mpv  使用播放器直接播放，推荐[mpv](mpv.io)
  -s START, --start START
                        start from INDEX to play/download playlist 配合 -l 使用，从播放列表的第X开始播放。
  --proxy PROXY         set proxy HOST:PORT for http(s) transfer 设置代理，默认使用系统的http(s)代理
  -t TIMEOUT, --timeout TIMEOUT
                        set socket timeout seconds, default 60s 设置网络传输的超时时间，默认是60s


```
 