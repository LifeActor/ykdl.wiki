## VideoEctractor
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

## implement
## Tools

* 浏览器的develop tool
* SWF decompiler:

  [jpexs-decompiler](https://github.com/jindrapetrik/jpexs-decompiler) (推荐)

  [RABCDAsm](https://github.com/CyberShadow/RABCDAsm)