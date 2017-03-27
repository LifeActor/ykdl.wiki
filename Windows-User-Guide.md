# Windows 用户指南

## 安装 Python (推荐 Python 3)

* 从 https://www.python.org/downloads/release/python-351/ 下载 Python 安装包

![python 35](https://cloud.githubusercontent.com/assets/832666/23829705/fec321b2-0733-11e7-8a39-adc60de54e54.png)

* 安装时选择 **ADD Python 3.5 to PATH**

![python3.4.4](https://cloud.githubusercontent.com/assets/832666/23829670/2e5d25b8-0733-11e7-81ae-859de121cc20.png)

## ykdl 的安装
### 预编译的 .exe 可执行文件
[releases](https://github.com/zhangn1985/ykdl/releases) 页面上有预编译的独立 .exe 可执行文件。

| 文件 | CPU | 兼容性 |
|:----:|:----:|:----:|
| ykdl-VERSION-full.zip | 64bit | Win7 and later |
| ykdl.exe | 64bit | Win7 and later |
| ykdl_win32-VERSION-full.zip | 32bit | WinXP and later|
| ykdl_win32.exe | 32bit | WinXP and later|

****-VERSION-full.zip 包中内置了 **ffmeg** 和 **mpv** 等依赖程序。

点击其中的`runme.bat`即可运行程序。

### 其他安装方法见 [Wiki 首页](https://github.com/zhangn1985/ykdl/wiki)

## FAQ

* 出现 ``UnicodeEncodeError: 'gbk' codec can't encode character '\u2764' in position 29:``

     这个一方面是 Windows 命令行提示符窗口的问题

     另一方面是因为 **`utf-8`** 到 `code page` 之间（自动）转换时，**`utf-8`** 包含了 `code page` 不支持的字符。

     出现了这个问题需要使用命令：`chcp 65001` 来解决。

     即使这样，也不能保证输出不乱码。

     以下是实验结果

    |  OS   |  defualt   |  chcp 65001  |
    |:-----:|:----------:|:------------:|
    | XP 中文版，py3.4  | 无错误，不乱码  | 无错误，显示乱码，下载正常  |
    | Win 8.1 英文版, py3.4  | 有错误  | 无错误，显示乱码，下载正常  |
