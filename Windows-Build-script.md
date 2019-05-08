build_ykdl.cmd
```
@echo off
copy /y "C:\Python34\Lib\site-packages\cykdl\__main__.py" "__main__.py" && md hooks
type nul > hooks\hook-ykdl.py
echo from PyInstaller.utils.hooks import collect_submodules>> hooks\hook-ykdl.py
echo,>> hooks\hook-ykdl.py
echo hiddenimports = [x for x in collect_submodules('ykdl')]>> hooks\hook-ykdl.py
copy /y "C:\Python34\Lib\site-packages\PyInstaller\hooks\hook-Crypto.py" hooks\hook-Crypto.py
C:\Python34\Scripts\pyinstaller.exe --onefile --noupx --additional-hooks-dir hooks --name ykdl "__main__.py"
copy /y dist\ykdl.exe ykdl.exe
rd /s /q __pycache__ build dist hooks && del __main__.py ykdl.spec
pause
```
1. 请确保已经安装好 PyInstaller
```
  pyinstaller --version
```

2. 注意 Python 的安装位置，如果与脚本中的不一致，请将脚本中的`C:\Python34`修改为 Python 的实际安装位置

3. 如果需要兼容 Windows XP ，推荐安装使用 [Python 3.4.4](https://www.python.org/downloads/release/python-344/) (Windows x86 MSI installer) 进行打包