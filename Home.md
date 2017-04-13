# Build from source

## 准备工作

目前 Ubuntu/Debian 和 Fedora 等比较新的 Linux 发行版本都已经加入了 TPM 2.0 软件栈开发工具.

这里以 Ubuntu 系统为例子, 介绍如何基于英特尔开源的 TPM 2.0 软件栈进行第三方应用的开发, 运行以下两条命令:

```
sudo apt-get update
sudo apt-get install libsapi-dev libsapi-utils
```
安装英特尔提供的开源 TPM 2.0 软件栈. 其中:
- 软件包 libsapi-utils 包括可执行文件 `/usr/sbin/resourcemgr` 即英特尔 TPM 资源管理器
- 软件包 libsapi-dev 包括 C 头文件和动态链接库, 将被分别安装到 `/usr/include/sapi /usr/include/tcti 和 /usr/lib/{CPU架构}-linux-gnu` 目录中去

## 安装扩展的 TPM 2.0 管理工具
运行命令:
```
sudo apt-get install tpm2-tools
```
安装因特尔提供的 TPM 2.0 客户端工具样例程序, 其中包括 `tpm2_nvlist`, `tpm2_nvdefine`, `tpm2_nvrelease` 等实用小命令.

以下三种方式可以查看每个命令的具体使用说明, 此处以 `tpm2_nvlist` 为例:
- 运行 `tpm2_nvlist --help`
- 运行 `man tpm2_nvlist`
- 查看 tpm2.0-tools 的在线文档: https://github.com/01org/tpm2.0-tools/blob/master/manual

## 安装微软 Simulator.exe 或 IBM software TPM simulator
参照 https://github.com/01org/TPM2.0-TSS 的 README 自述文档, 安装 Windows 或 Linux 版本的模拟器


Simulator.exe 是一个 Win32 控制台应用程序, 可以在 Windows 命令提示符下启动, 也可以鼠标直接双击运行

# 测试步骤
1. 启动模拟器
2. 启动 resourcemgr
`sudo resourcemgr -sim -tpmhost 127.0.0.1` 或其他IP地址