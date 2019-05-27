  该项目最初版本是基于 [manjaro-bootstrap](https://gitlab.manjaro.org/tools/maintenance-tools/manjaro-bootstrap) 而做的,
从 2019-05-06 版本开始，就使用 python3 重写并优化了 manjaro-bootstrap 的逻辑

## 内置软件

该发行版本只打包了最基本的软件, 以及有用的开发工具

* gzip, zip, unzip
* net-tools
* dnsutils
* iproute2
* iputils
* zsh
* tmux
* python3, pip3
* neovim
* dbus
* [pywslpath](https://github.com/riag/pywslpath)

基于 pywslpath 工具提供一些有用的 shell 函数，具体可以看 [这里](https://github.com/riag/manjaro-linux-for-wsl/wiki/pywslpath-%E5%B7%A5%E5%85%B7%E7%9A%84%E4%BD%BF%E7%94%A8)