
|   site   |    ability      |    comment                                        |
|----------|-----------------|---------------------------------------------------|
|  YouKu   |    Video        |                            |
|  Acfun   |    Video        |                                                   |
| Bilibili |   Video,Live    |                       |
|   163    |Video,Audio,Live |                       |
|   Sohu   |    Video        |有时直接播放会403，需要注意播放器的UA |
|  cctv    |    Video        |                       |
|  tudou   |    Video        |不支持播放列表，播放器的UA必须是空  |
|  iqilu   |    Video        |                       |
|  iqiyi   |    Video        |    部分视频仅支持高清和标清           |
|  joy     |    Video        | 激动网经常挂掉   |
|  ku6     |    Video        |                       |
|  kuwo    |    Video        |                       |
|  sina    |    Video        |                       |
|  qq      |   Video,Live    | 某些视频下载速度慢，没有修复的好办法 |
| Baomihua |    Video        |                       |
|  xiami   |    Audio        |                       |
| yinyuetai|    Video        |                       |
|  baidu   |    Audio        | 只支持专辑作为播放列表 |
|  douban  |    Audio        |                       |
|  huya    |   Video,Live    |                       |
|  leTv    |   Video,Live    |                       |
|  mgtv    |    Video        | 因下载速度过快而卡住，实现限速？|
|  bobo    |    Live         |                       |
|  douyu   |    Live, video  |                       |
| longzhu  |    Live         |                       |
|  panda   |    Live         |                       |
| zhanqi   |    Live         |                       |
| laifeng  |    Live         |                       |
| yizhibo  |    Live         |                       |
| taobao  |    Video         | 刚开始，还未完成 |
| weibo    |    video | |
| 看看新闻    |    video | |
|阳光tv，isuntv| video |  台湾视频|
|miaopai | video | |
|huajiao花椒 | live | |
|嵌入视频网站| video | 支持以下网站 优酷，土豆，QQ，搜狐，酷6，网易，爱奇艺，凤凰视频，微博视频 的视频嵌入|

对QQ视频的说明：据分析，QQ将旗下视频分为了多个区，每个区有不同的Ckey种子都不一样。而QQ对错误的Ckey非常宽容，于是空的Ckey也能得到正确的视频地址，但是被限速了。

现在问题来了，每个尝试解析QQ视频的人都只能得到其中一个区的算法，而这个算法应用与另一个区就是一个低速链接。所有尝试修复QQ的行为都会被证明为无效。