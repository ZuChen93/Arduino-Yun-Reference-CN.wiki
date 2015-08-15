# Console类

## 描述
Console类用于通过串口监视器模拟成的终端与Yun进行通讯。*[Console is the base class for all Bridge based calls for communicating with the Yun through the serial monitor as if it were a termnal]*它不会被直接调用，但是会在您使用相关的函数时被间接调用。

## 函数
- begin()
- end()
- buffer()
- noBuffer()
- connected()
- available()
- read()
- write()
- peek()
- flush()

---
## begin()
### 描述
开启一个可以通过串口监视器访问的终端会话、

### 语法
- Console.begin()

### 参数
无

### 返回值
无

## end()
### 描述
结束一个通过串口监视器访问的终端会话。

### 语法
- Console.end()

### 参数
无

### 返回值
无

## buffer()
### 描述
为Console设置缓冲区大小。

### 语法
- Console.buffer(size)

### 参数
- size：*int*类型，缓冲区大小

### 返回值
无

## noBuffer()
### 描述
移除用于Console的缓冲区。

### 语法
- Console.noBuffer()

### 参数
无

### 返回值
无

## connected()
### 描述
向回报告Console的连接状态。

### 语法
- Console.connected()

### 参数
无

### 返回值
- boolean类型

## available()
### 描述
获取可以从Console读入的字节（字符）数。这是已经到达并储存在接收缓冲区中的数据。*available()*继承自Stream类。

## 语法
- Console.available()

## 参数
无

##返回值
可以读取的字节数

## read()
### 描述
读取从Console连接中发来的数据。*read()*继承自Stream类。

### 语法
- Console.read()

### 参数
无

### 返回值
- *int*类型：即将收到数据的首个字节（如果数据不可用会返回-1）

## write()
### 描述
向Console写入数据。这个数据可以是一个字节或者是一组字节。*write()*继承自Stream类。

### 语法
- Console.write(val)
- Console.write(str)
- Console.write(buf, len)

### 参数
- val：包含单个字节的值
- str：包含一组所发送字节的字符串
- buf：包含一组所发送字节的数组
- len：缓冲区的长度

### 返回值
- *byte*类型，已写入的字节数。在编程中可以选择性的读取这个值*[Reading the number is optional]*。

## peek()
### 描述
返回从Console发来的下一个字节（字符），但是不把它从内置缓冲区中删除。连续调用*peek()*会返回相同字符，应该在后面调用*read()* *[as will the next call to read()]*。*peek()*继承自Stream类。

### 语法
- Console.peek()

### 参数
无

### 返回值
- *int*类型，即将收到数据的首个字节（如果数据不可用会返回-1）

## flush()
### 描述
清空Console缓存中的所有字节。等待发送的数据传输完成。

### 语法
- Process.flush()

### 参数
无

### 返回值
无

-----
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">Arduino Yun Reference CN</span> 由 <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/ZuChen93/Arduino-Yun-Reference-CN" property="cc:attributionName" rel="cc:attributionURL">Chen</a> 创作，采用 <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">知识共享 署名-相同方式共享 4.0 国际 许可协议</a>进行许可。<br />基于<a xmlns:dct="http://purl.org/dc/terms/" href="arduino.cc" rel="dct:source">arduino.cc</a>上的作品创作。