# 英文原始资料来源
* TPM Rev 2.0 Part 1 Architecture: [在线浏览英文PDF文档01.38版本](https://trustedcomputinggroup.org/wp-content/uploads/TPM-Rev-2.0-Part-1-Architecture-01.38.pdf), 或[访问TCG官方网站](https://trustedcomputinggroup.org/tpm-library-specification/)查阅其他历史版本.
# 第 1 章: TPM 2.0 专用字节序定义
TCG 提出的字节序与传统的 Internet 网络字节序的定义存在差异.
两者收发单字节数据时是完全相同的, 而收发多字节数据时两者的字节序相反:
* TPM 2.0 专用字节序要求优先传送数据的最高八位(MSO: Most significant octet), 然后依次传送其次字节, 最后传送最低字节.
* Internet 网络字节序定义是优先传送最低八位, 然后依次传送后续字节, 最后传送最高八位.

例如: 对比两者如何将一个 32 位无符号正数`uint32_t length = 0x0000000A;`转换为 4 字节数据包`uint8_t packet[4]`:
* 按照 TPM 2.0 专用字节序, 传送的报文为`uint8_t packet[4] = {0x00, 0x00, 0x00, 0x0a}`
* 按照 Internet 网络字节序, 传送的报文为`uint8_t packet[4] = {0x0a, 0x00, 0x00, 0x00}`

# 第 18 章: TPM 2.0 串口通讯报文结构
## 18.1 节: 总体介绍
* Figure 10: 命令桢格式(如图-10)

* Figure 11: 应答桢格式(如图-11)

* Table 4: 列出图-10 和图-11 中的不同的分割线样式的具体含义解释
样式 | 含义
---- | ----
粗点划线|粗点划线分两种情况: 命令帧中的粗点划线后紧接一个4字节
实线|实线后紧接一个或多个parameters

## 18.2 节: 报头格式
* Figure 12: 通用报头格式
```
tag:
size:
code:
```
