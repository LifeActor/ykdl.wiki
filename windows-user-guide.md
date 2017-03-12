# Windows 用户指南

##安装python (推荐python3)
* https://www.python.org/downloads/release/python-351/
* **安装时选择“ADD Python3.5 to PATH”**
![python 35](https://cloud.githubusercontent.com/assets/832666/23829705/fec321b2-0733-11e7-8a39-adc60de54e54.png)
![python3.4.4](https://cloud.githubusercontent.com/assets/832666/23829670/2e5d25b8-0733-11e7-81ae-859de121cc20.png)
* 保证py文件关联python

![python 文件关联](https://cloud.githubusercontent.com/assets/832666/23829538/3013fd18-072f-11e7-8160-deeedb742440.png)

## 安装
### 预编译EXE应用程序
[release](https://github.com/zhangn1985/ykdl/releases) 页面上有预编译的独立EXE应用程序。

| 文件 | CPU | 兼容性 |
| ----| ----| -------|
| ykdl-VERSION-full.zip | 64bit | win7 and later |
| ykdl_win32-VERSION-full.zip | 32bit | winXP and later|

其中内置FFMPEG和MPV等依赖程序。

点击其中的runme.bat即可运行程序。

### 其余安装方法见[wiki首页](https://github.com/zhangn1985/ykdl/wiki)


##FQA

1, 出现：``UnicodeEncodeError: 'gbk' codec can't encode character '\u2764' in position 29:`` 怎么办？

     这个其实一大部分是windows CMD命令行窗口的问题

     另一部分是因为`utf-8` 到 `code page` 之间（自动）转换时，`utf-8`包含了 `code page` 不支持的字符。

     出现了这个问题需要使用命令：`chcp 65001` 来解决。

     即使这样，也不能保证输出不乱码。

     以下是实验结果


| OS  | defualt  | chcp 65001  |
|-----|----------|-------------|
| XP 中文版，py3.4  | 无错误，不乱码  | 无错误，显示乱码，下载正常  |
| win 8.1 英文版, py3.4  | 有错误  | 无错误，显示乱码，下载正常  |
