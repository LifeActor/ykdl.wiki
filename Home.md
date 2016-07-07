# YoukuDownLoader general help

## 简介

* 基本结构

    YoukuDownLoader分为两个部分

    1， pure python library ykdl module: `<PATH>/ykdl`

    2,  可执行文件: `bin/ykdl`



## 安装和升级

此处有2种方法

* 通过 pip

    本项目已经在pip上注册，可以通过pip安装。

    `pip install ykdl`   <-- python2/默认的python

    `pip3 install ykdl` <-- python3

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

    可执行文件: 通过setup.py/pip安装的，会由setuptools生成新的可执行文件。和源码中的`bin\ykdl`不同

    例如：

    `/usr/bin/ykdl`

    `~/.local/bin/ykdl`

     `c:\python34\Script\ykdl.exe`     <--python35的位置不一样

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
  -l, --playlist        Download as a playlist.
  -i, --info            Display the information of videos without downloading.
  -j, --json            Display info in json format.
  -m, --merge           merge download video (experimental)
  -F FORMAT, --format FORMAT
                        Video format code.
  -o OUTPUT_DIR, --output-dir OUTPUT_DIR
                        Set the output directory for downloaded videos.
  -p PLAYER, --player PLAYER
                        Directly play the video with PLAYER like mpv
  -s START, --start START
                        start from INDEX to play/download playlist
  --proxy PROXY         set proxy HOST:PORT for http(s) transfer
  -t TIMEOUT, --timeout TIMEOUT
                        set socket timeout seconds, default 60s


```
 