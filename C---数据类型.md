
## 位，字节，内存地址
一个数据在计算机内会以二进制，即0和1的组合的方式存储。比如说，数字15，在计算机内存储的形式是“1110”。一个二进制的值叫做一个比特（bit），而八个比特称作一个字节（byte，简称B）。  
计算机中有个地方叫RAM(随机存储器)。存储器被组织为称为存储器地址（或简称地址）的顺序单元。类似于街道地址如何用于查找街道上的给定房子，存储器地址允许我们在特定位置查找和访问存储器的内容。每个存储器地址保留的不是一个比特而是一个字节。这就好像一条街，街上每栋房子里会住一个字节，每栋房子会有一个地址。
![内存地址](https://www.studycpp.cn/basic/chapter4/intro/MemoryAddresses.webp)  
由于计算机上的所有数据都只是一个比特序列，因此我们使用数据类型（通常简称为“类型”）来告诉编译器如何以某种有意义的方式解释内存的内容。
## 数据类型
下表列出了七种基本的 C++ 数据类型：
| 类型 |关键字|含义|占用内存|范围|
| ---- | ---- |----|----|----|
|整形|int|一个整数|4字节|-2147483648 到 2147483647|
|浮点型|float|单精度浮点型，支持8位整数部分，23 位小数|4字节|+/- 3.4e +/- 38 |
|双浮点型|double|双精度浮点型，11 位指数，52 位小数|8字节|+/- 1.7e +/- 308|
|布尔型|bool|true/false|1字节|true、false|
|字符型|char|存储一个字符|1字节|
|宽字符型|wchar_t|存储一个字符|2字节|0-65535|
|无类型|void|空,无类型||n/a|  

一些基本类型可以使用一个或多个类型修饰符进行修饰：signed，unsigned，short，long。  
注：signed有符号的和unsigned无符号的中的符号指的是负号，如果是signed则存储的数据可以是负值，而unsigned则不能是负值，但是他们的区间长度是一样的。
### 数据类型的大小
数据类型的大小会根据编译器和所使用的电脑而有所不同。下面实例会输出您电脑上各种数据类型的大小。
```cpp
#include<iostream>  
#include <limits>
 
using namespace std;  
  
int main()  
{  
    cout << "type: \t\t" << "************size**************"<< endl;  
    cout << "bool: \t\t" << "所占字节数：" << sizeof(bool);  
    cout << "\t最大值：" << (numeric_limits<bool>::max)();  
    cout << "\t\t最小值：" << (numeric_limits<bool>::min)() << endl;  
    cout << "char: \t\t" << "所占字节数：" << sizeof(char);  
    cout << "\t最大值：" << (numeric_limits<char>::max)();  
    cout << "\t\t最小值：" << (numeric_limits<char>::min)() << endl;  
    cout << "signed char: \t" << "所占字节数：" << sizeof(signed char);  
    cout << "\t最大值：" << (numeric_limits<signed char>::max)();  
    cout << "\t\t最小值：" << (numeric_limits<signed char>::min)() << endl;  
    cout << "unsigned char: \t" << "所占字节数：" << sizeof(unsigned char);  
    cout << "\t最大值：" << (numeric_limits<unsigned char>::max)();  
    cout << "\t\t最小值：" << (numeric_limits<unsigned char>::min)() << endl;  
    cout << "wchar_t: \t" << "所占字节数：" << sizeof(wchar_t);  
    cout << "\t最大值：" << (numeric_limits<wchar_t>::max)();  
    cout << "\t\t最小值：" << (numeric_limits<wchar_t>::min)() << endl;  
    cout << "short: \t\t" << "所占字节数：" << sizeof(short);  
    cout << "\t最大值：" << (numeric_limits<short>::max)();  
    cout << "\t\t最小值：" << (numeric_limits<short>::min)() << endl;  
    cout << "int: \t\t" << "所占字节数：" << sizeof(int);  
    cout << "\t最大值：" << (numeric_limits<int>::max)();  
    cout << "\t最小值：" << (numeric_limits<int>::min)() << endl;  
    cout << "unsigned: \t" << "所占字节数：" << sizeof(unsigned);  
    cout << "\t最大值：" << (numeric_limits<unsigned>::max)();  
    cout << "\t最小值：" << (numeric_limits<unsigned>::min)() << endl;  
    cout << "long: \t\t" << "所占字节数：" << sizeof(long);  
    cout << "\t最大值：" << (numeric_limits<long>::max)();  
    cout << "\t最小值：" << (numeric_limits<long>::min)() << endl;  
    cout << "long long: \t" << "所占字节数：" << sizeof(long long);
    cout << "\t最大值：" << (numeric_limits<long long>::max)();
    cout << "\t最小值：" << (numeric_limits<long long>::min)() << endl;
    cout << "unsigned long: \t" << "所占字节数：" << sizeof(unsigned long);  
    cout << "\t最大值：" << (numeric_limits<unsigned long>::max)();  
    cout << "\t最小值：" << (numeric_limits<unsigned long>::min)() << endl;  
    cout << "double: \t" << "所占字节数：" << sizeof(double);  
    cout << "\t最大值：" << (numeric_limits<double>::max)();  
    cout << "\t最小值：" << (numeric_limits<double>::min)() << endl;  
    cout << "long double: \t" << "所占字节数：" << sizeof(long double);  
    cout << "\t最大值：" << (numeric_limits<long double>::max)();  
    cout << "\t最小值：" << (numeric_limits<long double>::min)() << endl;  
    cout << "float: \t\t" << "所占字节数：" << sizeof(float);  
    cout << "\t最大值：" << (numeric_limits<float>::max)();  
    cout << "\t最小值：" << (numeric_limits<float>::min)() << endl;  
    cout << "size_t: \t" << "所占字节数：" << sizeof(size_t);  
    cout << "\t最大值：" << (numeric_limits<size_t>::max)();  
    cout << "\t最小值：" << (numeric_limits<size_t>::min)() << endl;  
    cout << "string: \t" << "所占字节数：" << sizeof(string) << endl;  
    // << "\t最大值：" << (numeric_limits<string>::max)() << "\t最小值：" << (numeric_limits<string>::min)() << endl;  
    cout << "type: \t\t" << "************size**************"<< endl;  
    return 0;  
}
```
在我的电脑上它输出了这个：
![](https://s3.bmp.ovh/imgs/2024/07/08/51f1dd3c51713452.png)
不同电脑可能不一样。
### 溢出
C++20标准中定义：
> 如果在表达式求值期间，结果没有在数学上定义，或者不在其类型的可表示值范围内，则行为是未定义的。
通俗地说，这称为溢出。

假如我们将一个极大的数分配给int，由于int的上限只能到2148473647，所以结果不在其类型的可表示值范围内，因此引发了未定义的行为。通俗的说，这就叫溢出。
比如：
```cpp
int a = 11111111111111111111111111111111111;
```
此时编译器发出了警告：
![](https://s3.bmp.ovh/imgs/2024/07/08/c8bfc7b20bcd59e5.png)  
因此，如果怀疑对象可能需要存储超出其范围的值，请使用范围更大的类型！

__下面是一些拓展内容：__  
对于无符号的整数来说则会有另外的一种情况。如果无符号值超出范围，则将其除以大于类型最大数的一，并仅保留余数。这里有另一种思考同一件事的方法。大于类型所表示的最大数的任何数字都会“重新开始计数”（有时称为“模环绕”）。例如下面的实例：
```cpp
#include <iostream>

int main()
{
    unsigned short x{ 65535 }; // 最大的16位无符号整数
    std::cout << "x was: " << x << '\n';

    x = 65536; // 65536 溢出, 所以重新取值
    std::cout << "x is now: " << x << '\n';

    x = 65537; // 65537 溢出, 所以重新取值
    std::cout << "x is now: " << x << '\n';

    return 0;
}
```
最终的输出为：
```
x was: 65535
x is now: 0
x is now: 1
```
当然重新计数也可以换另一个方向。如果有一个2字节无符号整数0，那么-1将环绕到取值范围的最大值，产生值65535，-2折回至65534。以此类推。
>由于使用无符号整数的环绕行为，游戏开发历史中发生了许多显著的错误。在街机游戏Donkey Kong中，由于溢出漏洞，用户没有足够的奖励时间来完成关卡，因此不可能超过22级。  
>在PC游戏《文明》中，甘地经常是第一个使用核武器的人，这似乎与他预期的被动性格背道而驰。玩家们有一种理论，甘地的侵略特性最初设置为1，但如果他选择民主政府，他当前的侵略值会降低2。这将导致他的侵略性溢出到255，使他侵略达到最大！然而，Sid Meier（游戏的作者）澄清说，事实并非如此。
## 显式类型转换（static_cast）
显式类型转换允许我们显式地告诉编译器将值从一种类型转换为另一种类型，并且我们对转换的结果承担全部责任（这意味着，如果转换导致值的丢失，则是我们的错）。
它的语法为：
```cpp
static_cast<新类型>(表达式)
```
static_cast从表达式中获取值作为输入，并返回转换为newtype指定的类型的值（例如int、bool、char、double）。
比如下面这个实例：
```cpp
int i = 10.5;
float f = static_cast<float>(i); // 静态将int类型转换为float类型
std::cout<<f<<endl;
```
它的输出会是10。某些类型转换始终是安全的（例如int到double），而其他类型转换可能会导致在转换过程中更改值（例如double到int）。
