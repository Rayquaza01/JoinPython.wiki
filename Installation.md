Get your Join API key from [Join's web client](https://joinjoaomgcd.appspot.com/) and enter it when requested.
#Windows Installation
Requires [Git for Windows](https://git-for-windows.github.io/) and [Python 3.x](https://www.python.org/downloads/)
##Main Setup
Open Command Prompt as administrator and run these commands:
```
cd %userprofile%
git clone https://github.com/Rayquaza01/JoinPython
cd JoinPython
joinsetup.py --devices
powershell ./addtopath.ps1
```
Omit the last command if you do not want to add the file to your path or if you want to do it manually
#Linux Installation
Only tested on Bash on Ubuntu on Windows
##Main Setup
Open a terminal and run the following commands:
```
cd ~
git clone https://github.com/Rayquaza01/JoinPython
cd JoinPython
chmod -x join.py
chmod -x joinsetup.py
joinsetup.py --devices
echo "export PATH=$PWD:$PATH" >> ~/.bashrc
```
Omit the last command if you do not want to add the file to your path or if you want to do it manually.