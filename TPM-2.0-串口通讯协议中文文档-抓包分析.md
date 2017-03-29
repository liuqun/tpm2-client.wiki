# 英文原始资料来源
本文插图截取自以 TCG 文档:
* TPM Rev 2.0 Part 1 Architecture: [在线浏览英文PDF文档01.38版本](https://trustedcomputinggroup.org/wp-content/uploads/TPM-Rev-2.0-Part-1-Architecture-01.38.pdf), 或[访问TCG官方网站](https://trustedcomputinggroup.org/tpm-library-specification/)查阅其他历史版本.

# 第 7 章 - 第 7.1 节: 字节序定义
TCG 定义的数据高低位传输格式与传统的 Internet 网络字节序大致相同:

TPM 2.0 专用字节序要求优先传送数据的最高八位(MSO: Most significant octet), 然后依次传送其次字节, 最后传送最低字节. 链路层数据传输总是先发送最高位, 最后发送最低位. 
与 RFC 4034 唯一的区别是两者描述第 0 位数据时所指的对象不同, TPM 2.0 定义最低位 bit.0=2^0, 最高位 bit.n=2^n
RFC 4034 定义第 0 位是指链路层最先发送的数据位, 即最高位 2^n

桌面应用(X86平台)进行字节序转换的例子:
* 内存中一个 32 位无符号整数`uint32_t length=15;`转换为 4 字节数据包`uint8_t packet[4];`, 按照字节序约定, 传送的报文为`uint8_t packet[4] = {0x00, 0x00, 0x00, 0x0F}`, 等价于`htonl()`函数
* 内存中一个 16 位无符号整数`uint16_t tag=0x8002;`按照字节序约定, 转换为 2 字节数据包的结果为`uint8_t packet[2] = {0x80, 0x02}`, 等价于`htons()`函数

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
  当 tag=0x8002 时表示命令桢具有 authorizationSize 字段, 与该命令桢对应的应答桢则具有 parameterSize 字段, 同时命令(或应答)桢报文的 Authorization Area 区域具有一个或多个 session 数据块. <br />
  当 tag=0x8001 时表示不具有上述字段
* size:整个报文的长度, 包括前面2字节tag字段和4字节的size字段本身
* code:对应命令桢和应答桢分别存放 4 字节的 commandCode 或 4 字节的 responseCode

## 18.3: Handle 句柄编号字段
不同命令帧中的该字段可以包含 0 个至 3 个句柄编号, 大部分命令至携带一个 handle.
命令桢中携带不同数量对象句柄的例子:
* TPM2_Statup 命令不携带对象句柄
* TPM2_ChangeAuth 命令携带 2 个对象句柄, 一个指示被操作的对象(总是排在前面), 另一个指示 parent

而对于应答桢, 只有当报头中 responseCode 字段等于 TPM_RC_SUCCESS 时才可能携带若干个对象句柄.

## 18.4: Parameters 字段格式

不同命令桢中携带不同数量和类型 parameters 的一个例子:
* TPM2_Clear 命令的 parameters 字段为空(不需要参数)

因为 TPM 2.0 规范第21章(串口交互会话加密)中规定, 命令桢只加密第一个命令参数, 不加密其余参数, 所以, 如果遇到有两个以上的命令参数都需要加密传输的情况, 解决方法是定义一个容器参数, 将所有需要加密传输的参数都打包存放到这个容器之中. 例子:
* TPM2_CreatePrimary 命令参数 TPM2B_SENSITIVE_CREATE 就是这样一个容器结构体, 其内部含有 TPM2B_AUTH 和 TPM2B_SENSITIVE_DATA 两个子结构体, 因为 TPM2B_AUTH 和 TPM2B_SENSITIVE_DATA 同时都需要加密传输, 所以为 TPM_CreatePrimary 命令定义了前面提到的专用容器参数.

不同 TPM 命令参数的具体结构在 TPM 2.0 随附的 C 源码中均有相应的结构体定义, 定义这些结构体时均以前缀`TPM2B_`命名, 例如`TPM2B_DIGEST`, 详情需查阅 Part 2 文档.

