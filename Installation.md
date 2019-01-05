**This page is now outdated. It can be installed using pip by running `pip install joinpython` and then running `join.py --setup` and providing your API key when requested.**

Get your Join API key from [Join's web client](https://joinjoaomgcd.appspot.com/) and enter it when requested.

Windows installation requires [Git for Windows](https://git-for-windows.github.io/) and [Python 3.x](https://www.python.org/downloads/)
# Main Setup
Open a Command Prompt/terminal and run these commands:
```
git clone https://github.com/Rayquaza01/JoinPython
cd JoinPython
joinsetup.py -d
```
(You may or may not need to run `chmod -x join.py` and `chmod -x joinsetup.py` on Linux. I'm not sure...)
## Add to path [Windows]
To add the file to your system's path, either do it manually from the control panel, or run `[Environment]::SetEnvironmentVariable( "Path", $env:Path + ";" + (Get-Location).path, [System.EnvironmentVariableTarget]::Machine )` in an administrator Powershell from the JoinPython working directory.
## Add to path [Linux]
To add the file to your system's path, add the current path to your `~/.bashrc`, or you can add this line by running `echo "export PATH=$PWD:$PATH" >> ~/.bashrc` from the JoinPython working directory.