 pywslpath 工具是用于把 Windows 和 WSL Linux 的文件路径互相转换，具体使用看 [这里](https://github.com/riag/pywslpath)

需要注意的是，pywslpath 工具必须定义 WSL_DISTRO_ROOTFS_DIR 环境变量，否则很多功能都不能使用, 建议使用 [wsltty-launcher](https://github.com/riag/wsltty-launcher) 来启动 WSL Linux，因为 wsltty-launcher 会自动设置了这个环境变量

manjaro-linux-for-wsl 基于这个工具提供了一些有用的 shell 函数，方便大家使用

## update-winenv 函数
该函数会生成 ~/.winenv.sh 文件，该文件里定义了 windows 下常见的路径，方便在 WSL Linux cd 到 windows 目录，
如果是在 zsh 里运行该函数，还会覆盖 ~/.zprofile 文件，把常见的 windows 路径定义一个别名

这是我的 ~/.winenv.sh 

```
 export WINHOME="/mnt/c/Users/riag"
 export APPDATA="/mnt/c/Users/riag/AppData/Roaming"
 export LOCALAPPDATA="/mnt/c/Users/riag/AppData/Local"
 export WINDESKTOP="/mnt/c/Users/riag/Desktop"
 export PROGRAMFILES="/mnt/c/Program Files"
 export WINTEMP="/mnt/c/Users/riag/AppData/Roaming/Microsoft/Windows/Templates"
 export WINSYSDIR="/mnt/c/WINDOWS/system32"
 export WINDOWDIR="/mnt/c/WINDOWS"
 export PROGRAMDATA="/mnt/c/ProgramData"
```
我的 ~/.zprofile 文件内容

```
  hash -d windesktop=$WINDESKTOP
  hash -d programfiles=$PROGRAMFILES
  hash -d wintemp=$WINTEMP
  hash -d winsysdir=$WINSYSDIR
  hash -d windowdir=$WINDOWDIR
  hash -d programdata=$PROGRAMDATA
```


## wcd 函数

## wopen 函数

## wopen-wsl-home 函数

## vc/vcn 函数
