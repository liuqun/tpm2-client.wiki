# 英文原始资料来源
本文插图截取自以 TCG 文档:
* TPM Rev 2.0 Part 1 Architecture: [在线浏览英文PDF文档01.38版本](https://trustedcomputinggroup.org/wp-content/uploads/TPM-Rev-2.0-Part-1-Architecture-01.38.pdf), 或[访问TCG官方网站](https://trustedcomputinggroup.org/tpm-library-specification/)查阅其他历史版本.

# 第 7 章 - 第 7.1 节: TPM 2.0 专用字节序定义
TCG 提出了自己的字节序格式, 该格式与传统的 Internet 网络字节序有所不同:
收发单字节数据时, 两者是完全相同的; 而收发多字节长整数时, 两者的字节序相反,
* TPM 2.0 专用字节序要求优先传送数据的最高八位(MSO: Most significant octet), 然后依次传送其次字节, 最后传送最低字节.
* Internet 网络字节序定义是优先传送最低八位, 然后依次传送后续字节, 最后传送最高八位.

例如: 如何将一个 32 位无符号正数`uint32_t length=255;`转换为 4 字节数据包`uint8_t packet[4];`
* 按照 TPM 2.0 专用字节序, 传送的报文为`uint8_t packet[4] = {0x00, 0x00, 0x00, 0xFF}`
* 按照 Internet 网络字节序, 传送的报文为`uint8_t packet[4] = {0xFF, 0x00, 0x00, 0x00}`

另外, 按照 TPM 2.0 专用字节序传送明文字符串时, 字符串保持原样不变, 与 Internet 网络字节序的习惯一致. 传送多字节密文数据时, 发送和接收的字符串也保持原字节序不变. 按照 TPM 2.0 专用字节序进行数据传输时, 需要小心区分哪些数据是多字节的字符串, 哪些数据是多字节的长整数.

# 第 18 章: TPM 2.0 串口通讯报文结构
## 18.1: 总体介绍

> ![图-10.png](http://upload-images.jianshu.io/upload_images/1458798-0d7e5f2834f2ebbe.png) <br />
> 图-10

命令桢格式如图-10: 完整的命令帧包括以下5部分, 排列顺序不能颠倒, 第2和第5部分可以为空, 另外命令帧的第3和第4部分总是同时出现.
1. Header
2. Handles
3. Size of Authorization Area
4. Authorization Area
5. Parameters

>![图-11.png](http://upload-images.jianshu.io/upload_images/1458798-cf746ad63695d463.png) <br />
> 图-11

应答桢格式如图-11: 完整的应答帧包括以下5部分, 排列顺序不能颠倒, 第2和第4部分可以为空, 另外应答桢的第3和第5部分两者总是同时出现或同时为空.
1. Header
2. Handles
3. parameterSize (total size of Authorization Area and the parameter area before it)
4. Parameters
5. Authorization Area

> ![表-4.png](http://upload-images.jianshu.io/upload_images/1458798-ed7e86449fce3d8d.png) <br />
> Table 4: 列出图-10 和图-11 中的不同的分割线样式的具体含义解释

分割线样式|含义
:--:|:--
粗花纹线|粗花纹线后紧接0至3个handle句柄编号
粗点划线|在命令帧中, 粗点划线后要接一个4字节整数 authorizationSize; 在应答桢中, 粗点划线后紧接一个4字节整数 parameterSize. 只有以tag=0x8002开头的命令或应答帧具有该4字节整数字段
看不清的粗花纹线|看不清的粗花纹线后紧接具有一个或多个session数据块的Authorization Area区域. 只有以tag=0x8002开头的命令或应答帧具有该字段
实线|实线后紧接一个或多个parameter数据块

## 18.2: 报头格式
Figure 12: 通用报头格式
* tag:2字节, 取值范围tag=0x8001或0x8002. <br />
  当 tag=0x8002 时表示命令桢具有 authorizationSize 字段, 响应的应答桢具有 parameterSize 字段, 同时命令(或应答)桢报文中间的 Authorization Area 区域具有一个或多个 session 数据块. <br />
  当 tag=0x8001 时表示不具有上述资源
* size:整个报文的长度, 包括前面2字节tag和4字节的size本身
* code:对应命令桢和应答桢, 该位置分别存放 commandCode 和 responseCode
