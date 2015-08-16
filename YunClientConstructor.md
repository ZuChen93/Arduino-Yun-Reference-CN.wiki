# YunClient
## YunClient类
### 描述
YunClient类是基于调用Bridge，用于Yún上调用所有客户端的类。它不会被直接调用，但是会在您使用到相关的函数时被间接调用。

### 语法
- YunClient *client*

### 参数
- *client*：要引用的客户端名称

### 返回值
无

## stop()
### 描述
断开与服务器的连接

### 语法
- *client*.stop()

### 参数
- *client*：YunClient的实例

### 返回值
无

## connect()
### 描述
连接到一个指定的IP地址和端口。返回值用于指示是否成功连接。支持DNS域名解析。

### 语法
- *client*.connect()
- *client*.connect(*ip*,*port*)
- *client*.connect(*URL*,*port*)

### 参数
- *client*：YunClient的实例
- *ip*：客户端要连接的IP地址（长度为4的字节数组）
- *URL*：客户端要连接的域名（字符串类型，例如：“arduino.cc”）
- *port*：客户端要连接的端口号（int类型）

### 返回值
- boolean类型：如果连接成功返回true，否则返回false

## connected()
### 描述
检查客户端是否已经连接上。注意如果连接已关闭但是仍有数据传输的话，此时客户端会被视为**已连接**。

### 语法
- *client*.connected()

### 参数
- *client*：YunClient的实例

### 返回值
- boolean类型：如果客户端已连接则返回true，否则返回false。

## available()
### 描述
获取可读字节数（也就是说，数据集已经从已连接的服务器上写入到了客户端中）

available()继承自Stream类。

### 语法
- *client*.available()

### 参数
- *client*：YunClient的实例

### 返回值
可以读取的字节数

## read()
### 描述
读取从客户端已连接上的服务器中发来的数据（在最后一次调用read()的时候*[after the last call to read()]*）。

read()继承自Stream类。

### 语法
- *client*.read()

### 参数
- *client*：YunClient的实例

### 返回值
- *int*类型：即将收到数据的首个字节（如果数据不可用会返回-1）

## write()
### 描述
向客户端已连接的服务器写入数据。

### 语法
- *client*.write(data)


### 参数
- *client*：YunClient的实例
- *data*：要写入的字节或者字符

### 返回值
- *byte*类型，已写入的字节数。在编程中可以选择性的读取这个值*[Reading the number is optional]*。

## peek()
### 描述
从文件中读取字节，但指针不会进位。连续调用*peek()*会返回相同字符，应该在后面调用*read()* *[as will the next call to read()]*。

### 语法
- *client*.peek()

### 参数
- *client*：YunClient的实例

### 返回值
- *int*类型，即将收到数据的首个字节（如果数据不可用会返回-1）

## flush()
### 描述
丢弃所有已经写入到客户端但是还没有读取的数据。

### 语法
- *client*.flush()

### 参数
- *client*：YunClient的实例

### 返回值
无

-----
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">Arduino Yun Reference CN</span> 由 <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/ZuChen93/Arduino-Yun-Reference-CN" property="cc:attributionName" rel="cc:attributionURL">Chen</a> 创作，采用 <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">知识共享 署名-相同方式共享 4.0 国际 许可协议</a>进行许可。<br />基于<a xmlns:dct="http://purl.org/dc/terms/" href="arduino.cc" rel="dct:source">arduino.cc</a>上的作品创作。