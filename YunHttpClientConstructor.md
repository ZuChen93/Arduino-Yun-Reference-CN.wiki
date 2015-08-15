# HttpClient类
## HttpClient
### 描述
HttpClient类继承了Process类，

通过在Linux中创建一个HTTP客户端来将常用的cURL命令封装起来。

### 语法
- HttpClient *client*

### 参数
- *client*：需要引用的客户端名称

### 返回值
无

## get()
### 描述
cURL命令中`get`的封装。

此方法用于从服务器取得指定的URL。

### 语法
- *client*.get(*url*)

### 参数
- *client*：HttpClient类的实例
- *url*：要检索的包含url地址的字符串

### 返回值
无

## getAsynchronously()
### 描述
cURL命令中`get`的封装。此命令异步运行并且是无阻塞的。

此方法用于从服务器取得指定的URL。

### 语法
- *client*.getAsynchronously(*url*)

### 参数
- *client*：HttpClient类的实例
- *url*：要检索的包含url地址的字符串

### 返回值
无

## ready()
### 描述
减法由`getAsynchronously()`初始化的HTTP请求是否处于工作中。

### 语法
- *client*.ready()

### 参数
- *client*：HttpClient类的实例

### 返回值
- boolean类型：如果还处于请求工作中则返回false，如果请求完成则返回true。

## getResult()
### 描述
检查由`runAsynchronously()`创建的进程是否还处于运行中。

### 语法
- *client*.getResult()

### 参数
- *client*：HttpClient类的实例

### 返回值
- 同exitValue()

-----
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">Arduino Yun Reference CN</span> 由 <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/ZuChen93/Arduino-Yun-Reference-CN" property="cc:attributionName" rel="cc:attributionURL">Chen</a> 创作，采用 <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">知识共享 署名-相同方式共享 4.0 国际 许可协议</a>进行许可。<br />基于<a xmlns:dct="http://purl.org/dc/terms/" href="arduino.cc" rel="dct:source">arduino.cc</a>上的作品创作。