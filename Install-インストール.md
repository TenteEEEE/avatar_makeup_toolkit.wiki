# 自動インストール
ユーザのドキュメントフォルダに自動インストールします。

1. 以下のbatファイルの内容をメモ帳などにコピーして"install.bat"のような名前で保存
1. ファイルを右クリックし、管理者として実行する

```bat
@echo off
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
choco install git.install -y
choco install miniconda3 --params="/InstallationType:JustMe /AddToPath:1 /RegisterPython:1" -y
call refreshenv
cd %homedrive%%homepath%/documents
git clone https://temp@github.com/TenteEEEE/avatar_makeup_toolkit.git
cd avatar_makeup_toolkit
FOR /F "delims=~" %%f in (requirements.txt) DO conda install --yes "%%f" || pip install "%%f"
echo Avatar Makeup Toolkit setup is completed!!
pause
```

# Automatic Installer
This installer installs the toolkit in your document directory.

1. Copy the following bat file, then save it like "istall.bat"
1. Open the context menu, then run the bat file with administrator permission

```bat
@echo off
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
choco install git.install -y
choco install miniconda3 --params="/InstallationType:JustMe /AddToPath:1 /RegisterPython:1" -y
call refreshenv
cd %homedrive%%homepath%/documents
git clone https://temp@github.com/TenteEEEE/avatar_makeup_toolkit.git
cd avatar_makeup_toolkit
FOR /F "delims=~" %%f in (requirements.txt) DO conda install --yes "%%f" || pip install "%%f"
echo Avatar Makeup Toolkit setup is completed!!
pause
```
