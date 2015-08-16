# YunServer类
## YunServer
### 描述
YunServer是基于调用Bridge，用于处理Yún上所有与服务器有关操作的基类*[YunServer is the base class for all server server based calls on the Yun]*。它不会被直接调用，但是会在您使用相关的函数时被间接调用。

### 语法
- YunServer *server*

### 参数
- *server*：YunServer的实例名

## begin()
### 描述
通知服务器开始监听传入的连接。Bridge服务器占用本地主机的**5555端口**用于通讯。

### 语法
- *server*.begin()

### 参数
- *server*：YunServer的实例

### 返回值
无

## write()
### 描述
向所有连接到服务器的客户端写入数据

### 语法
- *server*.write(*data*)

### 参数
- *server*:YunServer的实例名
- *data*：要写入的数据（byte或者char类型）

### 返回值
- byte类型：返回已写入的字节数。在编程中可以选择性读取这个值。

> 下面的内容官网原话写的就文不对题，是译者结合源代码和编写测试程序得出的结论。

## listenOnLocalhost()
### 描述
设定仅监听从localhost（127.0.0.1）本地主机传入的连接。**此方法需要在begin()前调用**。Bridge服务器占用本地主机的**5555端口**用于通讯。

这里有一句Bridge示例程序中的原话说明了它的作用：
> Listen for incoming connection only from localhost(no one from the external network could connect)）

从源代码中不难发现其作用：
```Arduino
  String address = F("127.0.0.1");
  if (!useLocalhost)
    address = F("0.0.0.0");
  bridge.transfer(tmp, 3, (const uint8_t *)address.c_str(), address.length(), res, 1);
```
这里的useLocalhost的true和false对应着listenOnLocalhost还是noListenOnLocalhost

### 语法
- *server*.listenOnLocalhost()

### 参数
- *server*：YunServer的实例

### 返回值
无

## noListenOnLocalhost()
### 描述
设定监听本机所有地址（0.0.0.0）传入的连接（包含本地IP：127.0.0.1和主机IP）。**此方法需要在begin()前调用**。Bridge服务器占用本地主机的**5555端口**用于通讯。

### 语法
- *server*.noListenOnLocalhost()

### 参数
- *server*：YunServer的实例

### 返回值
无

## accept
### 描述
获取连接上的客户端

### 语法
- *server*.accept()

### 参数
- *server*：YunServer的实例

### 返回值
- YunClient对象

-----
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">Arduino Yun Reference CN</span> 由 <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/ZuChen93/Arduino-Yun-Reference-CN" property="cc:attributionName" rel="cc:attributionURL">Chen</a> 创作，采用 <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">知识共享 署名-相同方式共享 4.0 国际 许可协议</a>进行许可。<br />基于<a xmlns:dct="http://purl.org/dc/terms/" href="arduino.cc" rel="dct:source">arduino.cc</a>上的作品创作。