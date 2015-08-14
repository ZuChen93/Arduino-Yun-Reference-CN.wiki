# Process

## 描述
Process是用于给所有基于调用Bridge进行与Yun的shell通讯操作的基类*[Process is the base class for all Bridge based calls for communicating with the Yun's shell]*。它不会被直接调用，但是会在您使用相关的函数时被间接调用。

## 函数
- begin()
- addParameter()
- run()
- runAsynchronously()
- running()
- exitValue()
- close()
- runShellCommand()
- runShellCommandAsynchronously()
- available()
- read()
- write()
- peek()
- flush()
----
## begin()
### 描述
开启一个Linux命名进程。只有命令应该在这里被调用，随后可以调用*run()*或者*runAsynchronously()*，还可以选择使用*addParameter()*。命名金车工只有在执行*run()*后才会启动。

### 语法
- Process.begin(cmd)

### 参数
- cmd(*string*)：您想要运行的Linux命令

### 返回值
无

## addParameter()
### 描述
*addParameter()*用于给由*begin()*启动的Linux命令添加一个参数。您不需要在参数中手动添加空格，*addParameter()*会帮您在命令后插入。

### 语法
- Process.addParameter(param)

### 参数
- param(*string*)：您希望为命令添加的参数

### 返回值
无

## run()
### 描述
启动在*Process.begin()*中创建的Linux进程。

*run()*是阻塞函数。也就是说，一旦您调用了*Process.run()*，在这项操作完成前，sketch中不会发生任何事。此操作的执行时间取决于您正在执行的命令本身的执行时间。如果需要使用无阻塞方法，参见*runAsynchronously()*函数。

### 语法
- Process.run()

###参数
无

###返回值
- int类型（译者：Linux命令执行的返回值，实际调用了exitValue()）

## runAsynchronously()
### 描述
启动在*Process.begin()*中创建的Linux进程。

不同于*run()*，*runAsynchronously()*是非阻塞函数。Linux进程会在后台运行，同时您的sketch可以继续运行。

### 语法
- Process.runAsynchronously()

### 参数
无

### 返回值
无

## running()
### 描述
检查由*runAsynchronously()*启动的进程是否正在运行。

### 语法
- Process.running()

### 参数
无

### 返回值
- boolean类型

## exitValue()
### 描述
返回进程运行后的结束值（又叫作返回码）。被*run()*和*runShellCommand()*使用来返回用户所运行进程的返回状态。

如果进程执行成功，那么*exitValue()*会返回0。

如果在进程执行过程中发生错误，那么结束值将不是0。没有一个标准来定义这个数值是多少，它根据进程而定。参考进程的文档来了解数值所代表的意义。

###语法
- Process.exitValue()

### 参数
无

### 返回值
无符号整型。如果进程执行正确则为0。任何不是0的数值都代表在进程执行中发生了错误。这个是没有一个标准的定义是多少，它根据您所运行的进程而定。

## close()
### 描述
关闭由*runAsynchronously()*启动的进程。

### 语法
- Process.close()

### 参数
无

### 返回值
无

## runShellCommand()
### 描述
在Linux中启动一个shell命令。

*runShellCommand()*是一个阻塞函数。也就是说，一旦您调用了*Process.RunShellCommand()*，在这项操作完成前，sketch中不会发生任何事。此操作的执行时间取决于您正在执行的命令本身的执行时间。如果需要使用无阻塞方法，参见*runShellCommandAsynchronously()*函数。

### 语法
- Process.runShellCommand(cmd)

### 参数
- cmd：包含命令的字符串

### 返回值
- int类型（译者：同run()）

## runShellCommandAsynchronously()
### 描述
启动一个Linux的shell进程。

不同于*runShellCommand()*，*runCommandAsynchronously()*是非阻塞函数。Linux进程会在后台运行，同时您的sketch可以继续运行。

### 语法
- Process.runShellCommandAsynchronously(cmd)

### 参数
- cmd： 包含所执行命令的字符串

### 返回值
无

## available()
### 描述
获取可以从Linux连接中读取的字节（字符）数。这个数据已经到达并储存在接收缓存区中。available()继承自Stream类。

### 语法
- Process.available()

### 参数
无

### 返回值
- 可读取的字节数

### read()
### 描述
从Linux进程中读取发来的数据。*read()*继承自Stream类。

### 语法
- Process.read()

### 参数
无

### 返回值
- *int*类型：发来数据的首个字节（如果数据不可用则会返回-1）

## write()
### 描述
向一个Linux进程中写入数据。这个数据可以是一个字节或者是一组字节。*write()*继承自Stream类。

###语法
- Process.write(val)
- Process.write(str)
- Process.write(buf,len)

### 参数
- val：包含单个字节的值
- str：包含一组所发送字节的字符串
- buf：包含一组所发送字节的数组
- len：缓冲区的长度

### 返回值
- *byte*类型，已写入的字节数。在编程中可以选择性的读取这个值*[Reading the number is optional]*。

## peek()
### 描述
返回从Linux进程发来的下一个字节（字符），但是不把它从内置缓冲区中删除。连续调用*peek()*会返回相同字符，应该在后面调用*read()* *[as will the next call to read()]*。*peek()*继承自Stream类。

### 语法
- Process.peek()

### 参数
无

### 返回值
- int类型：即将收到数据的首个字节（如果数据不可用会返回-1）

## flush()
### 描述
清空Process缓存中的所有字节。等待发送的数据传输完成。

### 语法
- Process.flush()

### 参数
无

### 返回值
无

-----
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">Arduino Yun Reference CN</span> 由 <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/ZuChen93/Arduino-Yun-Reference-CN" property="cc:attributionName" rel="cc:attributionURL">Chen</a> 创作，采用 <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">知识共享 署名-相同方式共享 4.0 国际 许可协议</a>进行许可。<br />基于<a xmlns:dct="http://purl.org/dc/terms/" href="arduino.cc" rel="dct:source">arduino.cc</a>上的作品创作。