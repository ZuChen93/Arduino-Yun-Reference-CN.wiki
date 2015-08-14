# FileIO

## 描述
FileIO类是用于读写Yún上SD卡的基类。它是Bridge库的一部分。它不会被直接调用，但是它会在您使用到相关的函数时被间接调用。

在SD卡上创建一个空的名为**arduino**的文件夹以准备好您的SD卡用于读写操作。这样可以确保Yún创建一个连接来把SD卡映射到“/mnt/sd”路径。

## 函数

- FileSystem.begin()
- FileSystem.open()
- exists()
- mkdir()
- rmdir()
- remove()
- close()
- name()?
- rewindDirectory()
- openNextFile()
- seek()
- position()
- size()
- available()
- read()
- write()
- peek()
- flush()

---
## FileSystem.begin()
### 描述
初始化SD卡和FileIO类。它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- FileSystem.begin()

### 参数
无

### 返回值
- boolean类型：返回true表示成功，false表示失败。

## FileSystem.open()
### 描述
打开一个SD卡上的文件。如果文件被打开用于执行写入操作并且如果它不存在，则会被创建（但是里面包含的目录名必须存在）。

这项操作通过Bridge与Linux进行操作。

**注意**：一次只能打开一个文件。

### 语法
- FileSystem.open(filename)
- FileSystem.open(filename, mode)

### 参数
- filename：要打开的文件名，可以包含路径（用正斜杠'/'分隔）。
- mode（可选）：打开文件的模式，默认是*FILE_READ*，此参数有两种模式可供选择：
	- *FILE_READ*：打开文件用于读取，从文件起始部分执行操作。
	- *FILE_WRITE*:打开文件用于读取和写入，从文件的末尾部分执行操作。

### 返回值
返回一个打开文件的File对象引用，如果文件不能为打开，这个对象会被赋予boolean类型的false，也就是说您可以用if语句测试它的返回值。

## FileSystem.exists()
### 描述
测试文件或者文件夹是否存在于SD卡中。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- FileSystem.exists(*filename*)

### 参数
- *filename*：检查是否存在的文件名，其中还可以包含路径（用正斜杠'/'分割）

### 返回值
- boolean类型：返回true表示存在，false表示不存在。

## FileSystem.mkdir()
### 描述
此函数是`mkdir`命令附加`-p`参数的包装。`FileSystem.mkdir()`可以在SD卡上创建一个命名文件夹。

此操作通过Bridge与Linux进行通讯。

### 语法
- FileSystem.mkdir(*directory*)

### 参数
- *directory*：要创建的文件夹名称。可以用`/`创建从属文件夹。

### 返回值
- boolean类型：如果文件或者文件夹存在则返回true，否则返回false。

## FileSystem.rmdir()
### 描述
此函数是`rmdir`命令的包装。`FileSystem.rmdir()`用于删除SD卡上的空文件夹。在删除有文件的文件夹前，您必须先调用`FileSystem.remove()`。

此操作通过Bridge与Linux进行通讯。

### 语法
- FileSystem.rmdir(*directory*)

### 参数
- *directory*：要删除的文件夹名称

### 返回值
- boolean类型：如果执行成功返回true，反之为false。

## FileSystem.remove()
### 描述
此函数是`rm`命令的包装。`FileSystem.remove()`用于删除SD卡上的文件。

此操作通过Bridge与Linux进行通讯。

### 语法
- FileSystem.remove(file)

### 返回值
- boolean类型：如果执行成功返回true，反之为false。

## File对象
### 描述
通过FileIO操作的命名文件。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- File *filename*

### 参数
- filename：File实例的名称

### 返回值
无

## close()
### 描述
关闭一个文件，并确保写在其中的所有数据被保存在SD卡上。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.close(file)

### 参数
- *file* ：File类的一个实例（FileIO.open()的返回值）。

### 返回值
无

## rewindDirectory()
### 描述
rewindDirectory()函数将会将当前指针移动到SD卡中的文件夹的首个文件上。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.rewindDirectory()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

### 返回值
无

## openNextFile()
### 描述
报告目录中下一个文件或者文件夹。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
*file*.openNextFile()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

### 返回值
- char类型：路径中下一个文件或者文件夹

## seek()
### 描述
搜寻文件中的新位置，参数必须在0和文件容量大小之间（包括容量大小值）。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.seek(*pos*)

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）
- *pos*：要搜寻的位置（*unsigned long*数据类型）

### 返回值
- boolean类型：如果执行成功返回true，反之为false。

## position()
### 描述
获取文件中当前的指针位置（也可以说是下一个要读取或者要写入字节的位置）。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.position()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

### 返回值
- unsigned long类型：文件中的指针位置

## size()
### 描述
获取当前文件的容量大小。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.size()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

### 返回值
- unsigned long类型：文件容量大小的字节数

## available()
### 描述
检查文件是否有可以读取的字节。

available()继承自Stream类。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.available()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

### 返回值
- int类型：可读取的字节数

## read()
### 描述
从文件中读取字节。

read()继承自Stream类。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.read()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

###　返回值
- int类型：下一个字节（字符），如果没有字符可以读取则返回-1。

## write()
### 描述
向文件写入数据。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
file.write(data)
file.write(buf, len)

### 参数
- val：包含单个字节的值
- str：包含一组所发送字节的字符串
- buf：包含一组所发送字节的数组
- len：缓冲区的长度

### 返回值
- *byte*类型，已写入的字节数。在编程中可以选择性的取这个值*[Reading the number is optional]*。

## peek()
### 描述
从文件中读取下一个字节，但是指针不进位。连续调用*peek()*会返回相同字符，应该在后面调用*read()* *[as will the next call to read()]*。

*peek()*继承自Stream类。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.peek()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

### 返回值
- int类型：下一个字节（字符），下一个字节（字符），如果没有字符可以读取则返回-1。

## flush()
### 描述
flush()会在所有要发送的字符发送完毕后清空缓冲区。

flush()继承自Stream类。

它与Linux通过Bridge进行通讯。尽管实现的功能类似于SD库，但是它的底层代码和连接是不同的。

### 语法
- *file*.flush()

### 参数
- *file*：File类的一个实例（FileIO.open()的返回值）

### 返回值
无

-----
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">Arduino Yun Reference CN</span> 由 <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/ZuChen93/Arduino-Yun-Reference-CN" property="cc:attributionName" rel="cc:attributionURL">Chen</a> 创作，采用 <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">知识共享 署名-相同方式共享 4.0 国际 许可协议</a>进行许可。<br />基于<a xmlns:dct="http://purl.org/dc/terms/" href="arduino.cc" rel="dct:source">arduino.cc</a>上的作品创作。


