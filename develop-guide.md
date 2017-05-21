# Basic intro

## VideoEctractor

* prepare:

解析单个视频的函数，必须重载，需要返回一个`VideoInfo`的实例

* prepare_list:

解析播放的函数，需要支持播放列表时重载，需要返回一个`VideoInfo`实例的列表，列表中每一个元素是一个具体的视频信息。
或者用yeild返回一个生成`VideoInfo`的生成器。


## VideoInfo

* 结构：

| 成员 | 含义 | 类型 |
|-----| ----| -----|
| site | 网站名 | utf-8 String |
| title | 视频标题 | utf-8 String |
| artist | 视频作者 | utf-8 String |
| stream_types | 当前视频支持的清晰度 列表| list, 最好是 TD, HD, SD等组成的, 按清晰度排序 |
| streams | 视频的具体信息 | dict, 其中key来自stream_types |
|live | 是否为直播 | boolean |

* streams:

| key | container | video_profile | src | size |
|-----|-----------|---------------|-----|-------|
| 来自 stream_types | 具体的视频后缀 flv/mp4/m3u8 | 便于理解的key | 视频真实的链接，是一个列表| 视频的大小，可以是0，或float('inf')|

## 其他模块

| name | usage |
| ---- | ----- |
| compact | 兼容性，需要考虑兼容OS差异，py版本差异 |
| downloader | 内置下载器 |
| html | urllib.request的简单封装， 用于下载 页面 |
| match | re 的简单封装， 用于获取 title, vid |
| wrap | 外部工具的 简单 wrapper, player, ffmpeg |
| m3u8_wrap | 外部library  m3u8 的简单 wrapper, 用于解析m3u8 |
| cykdl/\_\_main\_\_.py | 主入口，一个例子，各种乱七八糟的东西 |

# support new sites
## implement
## Tools

* 浏览器的develop tool
* SWF decompiler:

  [jpexs-decompiler](https://github.com/jindrapetrik/jpexs-decompiler) (推荐)

  [RABCDAsm](https://github.com/CyberShadow/RABCDAsm)

# external develop guild

## things you need to know

* ykdl 是一个可以获取视频**真实**信息的python lib.
* ykdl 有内置的视频下载方法
* ykdl.py 是一个使用ykdl的例子
* ykdl [支持的网站列表](https://github.com/zhangn1985/ykdl/wiki/sites-status)

## 开始

    作为一个library，ykdl被使用的方式只有一个

        `from ykdl.commom import url_to_module`

    其返回值为一个具体的`site`，包含`parse` 和 `parse_playlist`两个方法。
    调用parse之后，会得到VideoInfo，从而获得视频的信息。

## 接下来？

     你可以根据cykdl/__main__.py，自由发挥了。