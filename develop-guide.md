# Basic intro

## VideoExtractor

* prepare:

解析单个视频的函数，必须重载，需要返回一个`VideoInfo`的实例

* prepare_list:

解析播放的函数，需要支持播放列表时重载，需要返回一个`VideoInfo`实例的列表，列表中每一个元素是一个具体的视频信息。
或者用yield返回一个生成`VideoInfo`的生成器。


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

### 第一步：

作为一个library，ykdl被使用的方式只有一个

`from ykdl.commom import url_to_module`

### 第二步：

`site, new_url = url_to_module(url)`

返回值：

`site`： 解析url的模块

`new_url`：和`url`相同或者是`url`做 http redirection 之后的网址

### 第三步：

如果解析的是一个列表：

`video_list = site.parser_list(new_url)`

返回值：

`video_list` ： 一个`video_info`的列表或者是一个生成`video_info`的生成器

如果解析的是单个视频：

`video = site.parser(new_url)`

返回值：

`video` ： 是一个video_info类型的变量

### 第四步：

根据返回值类型做相应的操作，可以调用内置下载器下载，或者外部下载器，或者是直接调用播放器播放。

## 参考代码

https://github.com/zhangn1985/ykdl/blob/master/cykdl/__main__.py