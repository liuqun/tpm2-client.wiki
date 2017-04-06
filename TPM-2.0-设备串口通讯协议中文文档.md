# 英文原始资料来源
本文插图截取自以下原始文档:

* A Practical Guide to TPM 2.0: Using the New Trusted Platform Module in the New Age of Security, ISBN 978-1-4302-6583-2, Will Arthur & David Challener, Apress Media LLC --> [在线浏览英文PDF电子书](http://www.apress.com/9781430265832)
* TPM Rev 2.0 Part 1: Architecture --> [在线浏览英文PDF文档01.38版本][tpm2part1architecture]
* TPM Rev 2.0 Part 2: Structures --> [在线浏览英文PDF文档01.38版本][tpm2part2structures]

访问 [TCG 官方网站 www.trustedcomputinggroup.org](https://trustedcomputinggroup.org/tpm-library-specification/), 可查阅上述文档的其他历史版本.

[tpm2part1architecture]: https://trustedcomputinggroup.org/wp-content/uploads/TPM-Rev-2.0-Part-1-Architecture-01.38.pdf

[tpm2part2structures]: https://trustedcomputinggroup.org/wp-content/uploads/TPM-Rev-2.0-Part-2-Structures-01.38.pdf

# 第 7 章 - 第 7.1 节: 字节序定义
TCG 定义的数据传输字节序与 RFC 4034 网络字节序相同:

TPM 2.0 优先传输数据的最高八位(MSO: Most significant octet), 然后依次传送其次低字节, 最后传送最低字节. 链路层数据传输总是先发送最高位, 最后发送最低位. 

TPM 与 RFC 4034 之间唯一的区别是两者描述第 0 位数据时的观察角度不同, 所指的对象不同:
* TPM 描述的第 0 位是数据的最低位(权重=2^0); 而最高位的权重=2^n (其中 n=7、15 或 31)
* RFC 4034 描述的第 0 位是按时间先后顺序定义串口最先发送的数据位为第 0 位(即权重=2^n 的最高位).

进行字节序转换的例子:
* PC机内存中一个 32 位无符号整数`uint32_t length=15;`转换为 4 字节数据包`uint8_t packet[4];`, 按照字节序约定, 转换后`uint8_t packet[4] = {0x00, 0x00, 0x00, 0x0F}`, 转换过程与`htonl()`函数一致
* PC机内存中一个 16 位无符号整数`uint16_t tag=0x8002;`按照字节序约定, 转换为 2 字节数据包后结果为`uint8_t packet[2] = {0x80, 0x02}`, 转换过程与`htons()`函数一致

传送明文字符串时, 字符串保持原样不变. 传送多字节密文数据时, 发送和接收的字符串也保持原字节序不变. X86平台下, 只有传送多字节整数时需要调整字节序.

# 第 18 章: TPM 2.0 串口通讯报文结构
## 18.1: 总体介绍
### 命令桢格式
> ![图-10.png](http://upload-images.jianshu.io/upload_images/1458798-0d7e5f2834f2ebbe.png) <br />
> 图-10

如图-10: 完整的命令帧包括以下5部分, 第2和第5部分可以为空, 第3和第4部分总是同时出现. 但各部分排列顺序不能颠倒.
1. Header（在[第18章第2小节](#182-header)中介绍）
2. Handles（在[第18章第3小节](#183-handles)中介绍）
3. Authorization size: size of authorization area
4. Authorization area（在[第18章第6小节](#186-authorization-area)中介绍）
5. Parameters

### 应答桢格式
>![图-11.png](http://upload-images.jianshu.io/upload_images/1458798-cf746ad63695d463.png) <br />
> 图-11

如图-11: 完整的应答帧包括以下5部分, 第2和第4部分可以为空, 第5部分的字节数需具体计算=responseSize-报头长度-若干个Handles的总长度-4-parameterSize. 各部分排列顺序也不能颠倒或交换.
1. Header（在[第18章第2小节](#182-header)中介绍）
2. Handles（在[第18章第3小节](#183-handles)中介绍）
3. Parameter size（注：在[第18章第5小节](#185-authorizationsize-and-parametersize)中介绍）
4. Parameters
5. Authorization area（在[第18章第6小节](#186-authorization-area)中介绍）

> ![表-4.png](http://upload-images.jianshu.io/upload_images/1458798-ed7e86449fce3d8d.png) <br />
> Table 4: 列出图-10 和图-11 中的不同的分割线样式的具体含义解释

分割线样式|含义
:--:|:--
花纹线|花纹线后紧接0至3个handle句柄编号
粗点划线|在命令帧中, 粗点划线后要接一个4字节整数 authorizationSize; 在应答桢中, 粗点划线后紧接一个4字节整数 parameterSize. 只有以tag=0x8002开头的命令或应答帧具有该4字节整数字段
颜色极浅的粗花纹线|颜色极浅的粗花纹线（请原谅此处截图不够清晰，原图如此）后紧接具有一个或多个session数据块的Authorization Area区域. 只有以tag=0x8002开头的命令或应答帧具有该字段
实线|实线后紧接一个或多个parameter数据块

## 18.2: Header

报头格式

Figure 12: 通用报头格式
* tag:2字节, 取值范围tag=0x8001或0x8002. 具体含义: <br />
  当 tag=0x8002 时表示命令桢具有 authorizationSize 字段, 与该命令桢对应的应答桢则具有 parameterSize 字段, 同时命令(或应答)桢报文的 Authorization Area 区域具有一个或多个 session 数据块. <br />
  当 tag=0x8001 时表示不具有上述字段
* size:整个报文的长度, 包括前面2字节tag字段和4字节的size字段本身
* code:对应命令桢和应答桢分别存放 4 字节的 commandCode 或 4 字节的 responseCode

## 18.3: Handles

句柄编号字段

不同命令帧中的该字段可以包含 0 个至 3 个句柄编号, 大部分命令只携带一个 handle.
命令桢中携带不同数量对象句柄的例子:
* TPM2_Statup 命令不携带对象句柄
* TPM2_ChangeAuth 命令携带 2 个对象句柄, 一个指示被操作的对象(总是排在前面), 另一个指示 parent 对象

而对于应答桢, 只有当报头中 responseCode 字段等于 TPM_RC_SUCCESS 时才可能携带若干个对象句柄.


## 18.4: Parameters

参数字段

不同命令桢中携带不同数量和类型 parameters 的一个例子:
* TPM2_Clear 命令的 parameters 字段为空(不需要参数)

因为 TPM 2.0 规范第21章(串口交互会话加密)中规定, 命令桢只加密第一个命令参数, 不加密其余参数, 所以, 如果遇到有两个以上的命令参数都需要加密传输的情况, 解决方法是定义一个容器参数, 将所有需要加密传输的参数都打包存放到这个容器之中. 例子:
* TPM2_CreatePrimary 命令参数 TPM2B_SENSITIVE_CREATE 就是这样一个容器结构体, 其内部含有 TPM2B_AUTH 和 TPM2B_SENSITIVE_DATA 两个子结构体, 因为 TPM2B_AUTH 和 TPM2B_SENSITIVE_DATA 同时都需要加密传输, 所以为 TPM_CreatePrimary 命令定义了前面提到的专用容器参数.

不同 TPM 命令参数的具体结构在 TPM 2.0 随附的 C 源码中均有相应的结构体定义, 定义这些结构体时均以前缀`TPM2B_`命名, 例如`TPM2B_DIGEST`, `TPM2B_AUTH`等, 详情可查阅 TPM 2.0 Part 2 structures.


## 18.5: authorizationSize and parameterSize

* 当命令桢报头中 tag=0x8002 时, 该命令桢具有 authorizationSize 字段 <br />
  最小值=9, 而且不包括该字段本身所占的 4 字节长度 <br />
  最大值取决于 TPM 模块所支持的任何哈希算法所生成的摘要(digest)数据的最大字节数, 稍后 18.6 节中有详细描述
* 当应答桢报头中 tag=0x8002 时, 该应答桢具有长度为 4 字节的 parameterSize 字段 <br />
  最小值=0
* 计算 cpHash 和 rpHash 时均不包括本字段的4字节数据

## 18.6: Authorization Area

授权区域

* 当命令桢报头中 tag=0x8002 时, 授权区域中至少含有一个数据块, 最多不超过三个数据块
* 当命令桢报头中 tag=0x8001 时, 授权区域中必定为空

TPM 设备收到命令帧后, 依据每个对象各自的读写访问授权配置信息从命令帧的授权区域中读取对应的数据块.
授权区域可以由一至三个数据块组成:
* 命令帧中的每个数据块的格式如下18.6.2.1小节所示;
* 应答桢中的每个数据块的格式如下18.6.2.2小节所示;

### 18.6.1
同一个数据块中不能同时指定哪些互斥的选项:

* 一个数据块如果启用了密码授权模式, 就既不能同时再指定 encryption 和 decryption 选项, 也不能再指定 audit 选项;
* 一个数据块如果指定了 audit 选项, 就不能启用密码授权模式或组策略授权模式, 只能启用 HMAC 授权模式
* “启用了 HMAC 授权模式的数据块”、“启用了组策略授权模式的数据块”或“指定了 audit 选项的数据块”, 均可同时再指定 encryption 和 decryption 选项;
* 同一个数据块中可以同时指定 encryption 和 decryption 两个选项;
* 三个数据块中, 至多只能有一个数据块中指定 encryption 选项;
* 三个数据块中, 至多只能有一个数据块中指定 decryption 选项;

#### 18.6.2.1 Command
![图-13.png](http://upload-images.jianshu.io/upload_images/1458798-26f526cf8e606dd7.png)

如图-13: 这是命令桢授权区域中每个授权数据块的结构, 其中各字段含义分别为:
1. 授权会话句柄编号, 4 字节, 指定要执行哪一种授权方式, 选择范围: 从 “TPM_RS_PW”、“一个 HMAC 会话对象”或“一个组策略会话对象"三者中任选其一;
2. Size of nonce, 2 字节;
3. Nonce, 0 至 size 字节, 该字段用于对抗录音回放攻击;
4. Attributes, 固定为1字节, 含有8个标记位代表执行本次授权操作的细节选项;
5. Size of authorization value, 2字节;
6. Authorization value, 即 HMAC 字段, 实际长度由 HMAC 摘要长度决定. 如果授权方式改为简易的 password 授权, 则该字段传送密码字符串, 字段的长度与密码字符串长度相同;

参见源文件: https://github.com/01org/TPM2.0-TSS/tree/master/include/sapi/tss2_tpm2_types.h
* 图-13所示报文结构与 [TPM 2.0 Part 2: Structures][tpm2part2structures] 中的 __Table 122: Definition of TPMS_AUTH_COMMAND Structure__ 结构体完全一致
* 图-14所示报文结构与 [TPM 2.0 Part 2: Structures][tpm2part2structures] 中的 __Table 123: Definition of TPMS_AUTH_RESPONSE Structure__ 结构体完全一致

#### 18.6.2.2 Response
![图-14.png](http://upload-images.jianshu.io/upload_images/1458798-47ae08f9685c2752.png)

如图-14: 这是应答桢授权区域的每个数据块的结构, 其中各字段含义分别为:
1. Size of nonce, 2 字节;
2. Nonce, 0 至 size 字节, 该字段用于对抗录音回放攻击;
3. Attributes, 固定为 1 字节, 含有 8 个标记位;
5. Size of acknowledgment, 2 字节;
6. Acknowledgment, 确认实际长度由 HMAC 摘要长度决定. 如果授权方式改为简易的 password 授权, 字段的长度为固定值;

### 18.6.3 Session Handles
命令帧授权区域由一至三个数据块组成, 每个数据块的 session handle 字段指定要执行哪一种授权模式, 可以从以下三种授权模式中任选其一(也可以任何一种授权模式都不选):

* TPM_RS_PW -- 直接通过密码进行授权;
* 一个 HMAC 会话对象 -- 通过 HMAC 会话进行授权;
* 一个 policy 会话对象 -- 通过组策略会话进行授权;

数据块排列顺序:

三个数据块可以分别根据需要选择密码授权、HMAC 会话授权或组策略会话授权这三种授权模式之中的任何一种, 但包含授权模式选择的数据块只能排在队列的前两个位置.
不选择授权模式而仅仅用于指定 encryption/decryption/audit 选项的数据块应该被排在最后. 可能被排在位置三, 也可能排在位置二或位置一, 这取决于队列前面的已经有几个数据块.
密码授权可以出现一次、两次或不出现(最多出现两次, 占用队列的位置一和位置二).
HMAC 授权至多出现一次或不出现.
组策略授权至多出现一次或不出现.

### 18.6.3 Session Attributes
该字段长度为 1 字节, 包含 6 个标记位和 2 个保留位, 对应 [TPM 2.0 Part 2: Structures][tpm2part2structures] 中定义的 __Table 32: Definition of UINT8 TPMA_SESSION Bits__

掩码|用途
-|-
0x01|continueSession位, 标记当前命令执行完毕后是否保留会话. 特例: 当命令帧只启用密码授权而非HMAC会话或组策略会话授权时该标记位没有任何意义并将在应答桢中标记为1
0x02|auditExclusive位与audit位同时起作用, 首先 check if the session is exclusive or not, 然后决定是否执行该命令帧
0x04|auditReset位与audit位同时起作用, 重置清空 audit 摘要
0x08|保留
0x10|保留
0x20|decrypt位, 提示本次发送的命令帧中第一个参数已经按照约定的对称算法加密处理过, 请按照约定解析参数
0x40|encrypt位, 指示应答帧必须按照约定的格式加密回传第一个参数
0x80|audit位, 指示启用 auditExclusive 和 auditReset 位

## 18.7 Command Parameter Hash
命令帧校验和 = 散列算法H(命令码||命令帧各个handle对应的密钥Name字符串||命令参数)

## 18.8 Response Parameter Hash
应答桢校验和 = 散列算法H(TPM_RC_SUCCESS||命令码||命令参数)

只有当命令执行成功时才需要计算应答桢校验和, 出于版本兼容性的考虑, 要求将冗余的应答码TPM_RC_SUCCESS也包含进去, 一并计算校验和.

## 18.9 命令帧举例

![example](images/WillArthur-book-page-173.png)

## 18.10 应答桢帧举例