# Base class

## VideoEctractor

* prepare:

解析单个视频的函数，必须重载，需要返回一个`VideoInfo`的实例

* prepare_list:

解析播放的函数，需要支持播放列表时重载，需要返回一个`VideoInfo`实例的列表，列表中每一个元素是一个具体的视频信息。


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
* ykdl.\_\_main\_\_ 是一个使用ykdl的例子
* ykdl [支持的网站列表](https://github.com/zhangn1985/ykdl/wiki/sites-status)

## 开始

    作为一个library，ykdl被使用的方式只有一个

        `from ykdl.commom import url_to_module`

    其返回值为一个具体的`site`，包含`parse` 和 `parse_playlist`两个方法。

## 接下来？

     你可以自由发挥了。