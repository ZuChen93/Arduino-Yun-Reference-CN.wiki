## Mailbox类
### 描述
Mailbox类是基于调用Bridge，使用mailbox接口来实现Yún上两个处理器之间通讯的基类。

### 语法
- begin()
- end()
- readMessage()
- writeMessage()
- writeJSON()
- messageAvailable()

---

## begin()
### 描述
开启Linux和Arduino处理器的mailbox。

### 语法
- Mailbox.begin()

### 参数
无

### 返回值
无

## end()
### 描述
关闭在Linux和Arduino处理器上所有现存的mailbox。

### 语法()
- Mailbox.end()

### 参数
无

### 返回值
无

## readMessage()
### 描述
收取一条消息并储存在一个String对象中。

### 语法
- Mailbox.readMessage(*buffer*,*size*)

### 参数
- *buffer*：String类型，用于存储消息内容的缓冲区
- *size*：unsigned int类型，最大长度**128**，消息的字节数

### 返回值
从Bridge.transfer()收到的消息

## writeMessage()
### 描述
从32U4想AR9331发送消息

### 语法
- Mailbox.writeMessage(*buffer*,*size*)
- Mailbox.writeMessage(*content*)

### 参数
- *buffer*：int类型，要发送消息的缓冲区
- *size*：unsigned int类型，最大长度**128**，消息的字节数
- *content*：String类型，所要发送的消息内容

### 返回值
无

## writeJSON()
### 描述
从32U4向AR9331发送JSON消息。

### 语法
- Mailbox.JSON(*message*)

### 参数
- *message*：String类型，所要发送的消息内容

### 返回值
无

## messageAvailable()
### 描述
检查并返回下一条可读消息的长度。

### 语法
- Mailbox.messageAvailable()

### 参数
无

### 返回值
- int类型：下一条可读消息的长度。如果队列中无消息则返回0。

-----
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">Arduino Yun Reference CN</span> 由 <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/ZuChen93/Arduino-Yun-Reference-CN" property="cc:attributionName" rel="cc:attributionURL">Chen</a> 创作，采用 <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">知识共享 署名-相同方式共享 4.0 国际 许可协议</a>进行许可。<br />基于<a xmlns:dct="http://purl.org/dc/terms/" href="arduino.cc" rel="dct:source">arduino.cc</a>上的作品创作。