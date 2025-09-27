# 类和对象
## 类的定义
```cpp
class NN//NN是类名，class是定义类的关键字
{
	//类的主体，包含类的成员
	//变量称为类的属性或成员变量
	//函数称为类的方法或成员函数
};
 
class NN
{
	void a(int h)
	{
		//...
	}
	int c;
	int k;
};
这样写，里面的函数，会被编译器认为是内联函数
 
第二种，可以把声明留在类里，定义放在外面或别的文件
比如类的声明在.h文件，定义在.c文件
.h文件
class NN
{
	void a(int h);
 
	int c;
	int k;
};
.c文件
void NN::a(int h)
{
	//...
}
注意，这里要类名::
因为要用作用域限定符来指定函数究竟是哪个作用域的
 
注意，不要出现函数的形参和类里别的变量名或函数名相等的情况，容易出错
也容易混淆，一般对要加前缀或后缀区分,在函数中，如果没有指定作用域，那么编译器对于作用域，优先搜索
局部，再去全局变量或静态变量里找，有指定优先找指定
 
两种方法可以混用，在类里面定义的函数，虽然被认为是内联，但同样的
编译器也可以选择忽略
因此，长的函数定义放在外面，短的函数直接写在类里面
```
以下是一个实例
```cpp
这是在.h里面的
#include <iostream>  // 为了类内函数使用 std::cout

class MyClass {
public:
    // 构造函数声明（在 MyClass.cpp 中实现）
    MyClass(int value);

    // 【类内定义的函数】会被编译器视为“内联函数”（适合短小逻辑）
    void inlineFunc() {
        std::cout << "这是类内定义的内联函数\n";
    }

    // 【仅声明的函数】在 MyClass.cpp 中实现
    void nonInlineFunc();

    // 【类内定义的 const 内联函数】返回成员变量值
    int getValue() const {
        return m_value;
    }

private:
    int m_value;  // 私有成员变量
};

```
  
```cpp
这是.cpp函数的实现
#include "MyClass.h"  // 包含类声明

// 构造函数实现：用初始化列表给 m_value 赋值
MyClass::MyClass(int value) : m_value(value) {
    std::cout << "构造函数被调用，传入值: " << value << "\n";
}
/*MyClass::MyClass(int value)  // 构造函数定义

MyClass::：作用域限定符，表明这个函数是 MyClass 类的成员。
MyClass(int value)：构造函数名与类名相同，参数为 int value（用于初始化成员变量）。
2. 成员初始化列表 : m_value(value)
cpp
运行
: m_value(value)  // 初始化列表：用参数 value 初始化成员变量 m_value

作用：在构造函数体（{} 内的代码）执行之前，直接初始化类的成员变量 m_value。
等价于（但效率更高于）在构造函数体内赋值：
cpp
运行
MyClass::MyClass(int value) {
    m_value = value;  // 这是赋值，而非初始化
}*/

// nonInlineFunc 函数实现
void MyClass::nonInlineFunc() {
    std::cout << "这是 MyClass.cpp 中实现的非内联函数，成员变量值: " << m_value << "\n";
}

```
ciallo～  

```cpp
这里是main
#include "MyClass.h"  // 包含类声明
#include <iostream>

int main() {
    MyClass obj(42);  // 创建 MyClass 对象，调用构造函数

    obj.inlineFunc();       // 调用“类内定义的内联函数”
    obj.nonInlineFunc();    // 调用“cpp 中实现的非内联函数”
    std::cout << "通过 getValue() 获取的值: " << obj.getValue() << "\n";  // 调用类内 const 内联函数

    return 0;
}
```


## 作用域
::是作用域限定符，{}也是定义一个作用域，
```cpp
for(int i=0;i<10;i++)
{
    int a;
}
cout<<a;
我们这时候就会编译错误，因为a是在{}所规定的局部域里面
定义的，在外面就不能用了
```

## 访问限定
c++封装的方式，就是通过类将对象的属性和方法放在一起，通过访问权限，选择性的让外部用户调用接口（方法或对象）

访问限定分为：public公有，protected(保护）,private(私有)
注意：
1.public修饰的成员，可以在外面直接被调用

2.protected和private是不能在外面直接调用的（在这里pritected和private是一样的）

//注意，public在外面和类里面都能调用

3.访问限定符的作用域，直到遇到下一个访问限定符

4.如果没有遇到下一个，那就遇到类的}结束

5.class默认都是private,struct默认都是public(兼容c)

注意限定符是在我们写代码的时候限定我们调用的，在编译器编译之后，没有区别

class NN
{
public:
	void a(int h)
	{
		//...
	}
private:
	int c;
	int k;
};
运行本项目
cpp
运行

## 深浅拷贝
1默认构造（无参空  

2默认析（无参，空  

3默认拷贝构造  

规则如下：  
    如果用户定义有参构造函数，不再提供默认无参构造，但是还会提供拷贝，如果定义了拷贝，就不会再给你其他的了
```cpp
   class Person 
{
 public:
    Person()
    {
     std::cout<<"默认构造";   
    }
    Person(int age)
    {
     std::cout<<"有参的调用";
    }
    Person(const Person & p)
    {
     std::cout<<"有参的调用";//不写这一行，或者不写着一个拷贝构造，我在main里运行test也会得到p2=18
    }
    int m_Age;
}

void test01()
   
    P{erson p;
    p.m_Age=18
    Person p2(p)
    std::cout<<"p2的Age<< p2.m_Age <<endl；
    }
```
深浅考贝  

浅拷贝:简单赋值
深拷贝:在堆区重新申请空间，进行拷贝操作

浅拷贝就是逐字节把p1的东西复制给p2
int *m给p2怎么给？
指针在堆区，堆区的数据的address 0x0011原封不动得交给p2  
在这之后，我们执行析沟函数。
其他数据在栈，栈的规则是先进后出，p2先被释放，p2  
会把它指向的堆区内存删掉。然后到p1出栈的时候堆区的内存会重复释放

```cpp
浅拷贝的问题：  
    class Person 
{
 public:
    Person()
    {
        默认
    }
     Person(int age，int height)
    {
        new int(height);
        M_age=age;        
    }
    ~Person(){
        //析构代码，将堆区开辟的数据释放
        if(m_height !=NULL)
        {
            delete m_height;
            e_height=NULL;
        }
        }
    int M_age;
    int *m_height;//把这个数据开辟到堆区；
}

void test()
{
    Person p1(18,160);
    Person p2(p1)
    std::cout<<p1.m_Age<< *p1.m_height<<endl;
    std::cout<<p2.m_Age<<*p2.m_height<<endl;
    //输出正常，1,2都是189,160；
    //堆区手动释放，在test执行完后就会析构，把堆里面的数据释放了，但是会报错
    
}
深拷贝解决

自己写一个拷贝构造，重新在堆区申请一块内存存放160,我们不让p2指向p1原先的堆区地址，而是指向新生成的
Person(const Person &p)
    {
           m_Age=p.m_Age;
           m_height=new int(*p.m_height)//我们把p.m_height用*解出来，然后再开辟一块新空间交给p2，解决上述问题
    }
、
```
## 初始化列表

给类中的属性初始化  
语法: 构造函数():属性1(1),属性2（值2）...{} 
```cpp
//传统方式:
class Person
{
    Person(int a,int b ,int c){
        A=a;
        B=b;
        C=c;
    }
public:
    int A;
    int B;
    int C;   

}

//初始化成员列表方式:
class Person
{
    Person(int a,int b ,int c):A(a),B(b),C(c) {}
public:
    int A;
    int B;
    int C;   

}
void test()
{
    Person p(10,20,30); //有值了

}
```
## 类对象作为类的成员

c++类中的成员可以是另一个类的对象，我们称该成员为 对象成员
```cpp
class A{}
class B
{
    A a;//创了个A 的 实例
}
//B中有对象A作为成员，A为对象成员；那么创建B对象的时候
//A与B的构造熟先熟后呢？
答案是：A，对象成员会先构造；析构函数相反。
```

## 静态成员
### 静态成员变量   

    1.1所有对象共同享用同一份数据  
        只有一份了，你改了它别人也改了
    1.2在编译阶段分配内存  
    1.3类内声明,类外初始化
        必须有初始值

```cpp
1
class Person
{
public:
 //    大家都共享这一个A
    //类内声明,类外初始化操作
    static int m_A;
}
void test()
{
    Person p;
    cout<<p.m_A;//报错,（不写类外声明）
}

 int Persom::m_A=100;;//修改后，放到外面作为类外声明
2
void test02(){

    Person p;
    Person p2;
    cout<<p.m_A//输出100；
    p2.m_A=200;
    cout<<p.m_A//输出200;就是说所有实例化对象的
    //static成员变量是共享的。
}
静态成员变量的访问方式：
1.通过对象进行访问
2.通过类名访问：直接Person::m_A
3.静态成员变量也是有访问权限的
class Person
{
private:
 
    static int m_B}


 int Persom::m_B=100;;//修改后，放到外面作为类外声明

void test02(){
    cout<<Person::m_B;//访问不到的喔；
        
    
}
```
### 静态成员函数  

    所有的实例化对象都共同享用一个函数  

    静态成员函数只能访问静态成员变量(-_-)
```cpp
    public:
        static void func()
        {    
            m_A=100;//ok
            m_B=200;//not ok
            cout<<"Diaoyong";
        }
        int m_B;
// 1.通过对象 p.func()
// 2.类名  Person::func();

    static int m_A;
int Person::m_A=0; 
```

### 对象模型和this指针    
 在c++中，类的成员变量和成员函数分开储存，只有非静态成员变量才属于类的对象上;
 ```cpp
/*c++的成员变量和成员函数是分开储存的，每一个非静态的函数只会产生一个函数实例，也就是多个同类型的对象会 公用一块代码，那么问题是：这一块代码是如何区分那个对象调用自己的呢？

this指针，指向被调用的成员函数所属的对象
当形参和成员变量同名，this指针区分，
在类的非静态成员函数中返回对象本身，return *this 返回p1对象
大概就是 p1.函数()
        函数里面的同名变量用this->就是指代的p1的
*/

空指针可以使用函数，但是不能使用有成员变量的函数
写个if (this==NULL)
{
    return ;提高代码的鲁棒性
}
class Person
{    
public:
    Person(int age)
    {
        this->age=age;//区分,这下被this 指的age变成了int age
    }
    Person& PerosnADD(Person &p),//如果返回Person,那么返回的和自己不一样，是自己的复制。返回Person&,才是和this指的那个一样
    {
        this->age+=p.age
        return *this;}//this
    int age;
}



```
## 运算符重载
### 加法
```cpp
对于内置的数据类型，编译器知道如何进行运算
 
class Person{}
Person p1;
person p2;

Person p3=p1+p2;编译器不知道这是个什么玩意

通过自己写成员函数，来实现两个对象相加属性后，返回新的对象
Person operator+ (Person &p1,Person &p2)
{
    Person temp；
    temp.m_A=p1.m_A+p2.m_A
    return temp;
}

Person p3=p1+p2;

//1.成员函数重载+号:
//本质是Person p3=p1.operator+(p2)
class Person
{
public:

    Person operator+ (Person &p)
    {
        Person temp;
        temp.m_A=this->m_A+p.m_A;
        return temp;
    }
    int m_A;
    int m_B;

}
//2.全局：Perosn p3=operator+(p1,p2)
    
 Person operator+ (Person &p1,Person &p2)
    {
        Person temp;
        temp.m_A=p1.m_A+p2.m_A;//不要写this了
        return temp;
    }
运算符重载本身也可以重载
```
### 左移
<<
比如要cout<<Person p？

```cpp
不用成员函数，不然p在左侧
ostream & operator(ostream &cout，Person &p)
{
    //全局函数怎么才能访问私有成员呢？
    //友元： friend 加函数声明
    return cout;//链式追加思想，这样才能继续追加操作<<endl;
}
```
### 递增
通过递增重载运算符，实现自己的整型数据
a=10
cout <<++a；11
cout <<a；11
cout <<a++；10
cout <<a；11
```cpp
    
class MyInteger{
 friend ostream& operator<<(ostream& cout,MyInterger myint)
public:
1.前置递增
    MyInteger& operator++()//返回引用哦
    {
        n_Num++;//先递增
        return *this;   //再返回 
    }
2.后置递增
     MyInteger operator++()//返回引用哦
    {
        MyInteger temp=*this;//先记录结果
        n_Num++;   //再递增
        return temp;//记录结果 
    }
    MyInteger()
    {
        m_Num=0;
    }//构造初始化
private:
    int m_Num;
}

ostream& operator<<(ostream& cout,MyInterger myint)
{
    cout<<myint.m_NUM;
    return cout;

}
{
    MyInteger myint;

    cout<<++myint<<endl;
}
```
### 赋值的重载

编译器给一个类添加四种函数：默认构造，默认析构，默认拷贝，
和赋值运算符的 operator=，对属性进行拷贝
如果类中有属性指向堆区，赋值操作时也会出现深浅拷贝的问题

```cpp
类名& operator=(Person &p)
{
    if(m_Age !=NULL)
    {
        delete m_Age;
        m_Age=NULL
    }
    m_Age=new int(*p.m_Age)
    return *this;
}
```
### 关系：
```cpp
class Person
{
    Person(string name , int age )
    {
        m_Name=name;
        m_age=age;
    }
    //重载等等号
    bool operator==(Person &p){
        if(this->m_Name==p.Name && this->m_Age==p.age)
        {
            return ture;
        }
        return false;
    }
    int 
    string
}
void test()
{
    Person p1("TOM",18)
    Person p2("TOM",18)
    if([p1==p2])

} 
```
### 函数调用符号
()

仿函数
void operator()(传入参数){内容}
实例化类名():就会执行他 
```cpp
#include<iostream>
#include<string>
typedef std::string STRING;
 
// 打印输出类
class MyPrint{
    public:
    // 重载函数调用运算符
    void operator()(STRING test){
        std::cout<<test<<std::endl;
    }
 
};
 
// 正常的函数
void myprint02(STRING test){
    std::cout<<test<<std::endl; 
}
 
int main(){
    MyPrint myprint;
    myprint02("Hello World!"); // 正常的函数调用
    myprint("Hello World!"); // 仿函数调用，相当于 myprint 对象调用 void operator()(STRING test); , 字符串"Hello World"作为函数的参数传入函数。
    
    return 0;
}
// 输出：Hello World!
// 输出：Hello World!
```
## 考核三:自定义矩阵类
1.h文件
```cpp
#pragma once
#include <vector>
#include <iostream>
#include <stdexcept>
#include <string>

class MatrixException {
private:
    std::string message;
    
public:
    MatrixException(const std::string& msg) : message(msg) {}
    
    const char* what() const {
        return message.c_str();
    }
};

// 矩阵类
class Matrix {
private:
    int rows;  // 行数
    int cols;  // 列数
    std::vector<std::vector<double>> data;  // 存储矩阵数据

public:
    // 构造函数
    Matrix();                              // 默认构造函数
    Matrix(int r, int c);                   // 指定维度
    Matrix(int r, int c, double value);     // 指定维度和初始值
    
    // 运算符重载
    Matrix operator+(const Matrix& other) const;  // 矩阵加法
    Matrix operator*(const Matrix& other) const;  // 矩阵乘法
    friend std::ostream& operator<<(std::ostream& os, const Matrix& matrix); // 输出运算符
    
    // 基本操作
    void setValue(int row, int col, double value);  // 设置元素值
    double getValue(int row, int col) const;        // 获取元素值
    
    // 工具函数
    int getRows() const;     // 获取行数
    int getCols() const;     // 获取列数
    
    // 检查函数
    bool isSameDimension(const Matrix& other) const;      // 检查能否相加
    bool canMultiply(const Matrix& other) const;         // 检查能否相乘
};

2.cpp文件
           #include <vector>
#include <iostream>
#include <string> 
#include <sstream>
#include "matrix.h"
using namespace std;


Matrix::Matrix() : rows(0), cols(0) {}

// 2. 创建指定大小的矩阵，初始值为0
Matrix::Matrix(int r, int c) : rows(r), cols(c) {
    if (r < 0 || c < 0) {
        throw MatrixException("矩阵维度不能为负数: " + to_string(r) + "x" + to_string(c));//to_string 转换为char
    }
    
    data.resize(rows);
    for (int i = 0; i < rows; i++) {
        data[i].resize(cols, 0.0);
    }
}

// 指定大小的矩阵，并用指定值初始化
Matrix::Matrix(int r, int c, double value) : rows(r), cols(c) {
    if (r < 0 || c < 0) {
        throw MatrixException("矩阵维度不能为负数: " + to_string(r) + "x" + to_string(c));
    }
    
    data.resize(rows);
    for (int i = 0; i < rows; i++) {
        data[i].resize(cols, value);
    }
}

// 4. 设置矩阵元素的值
void Matrix::setValue(int row, int col, double value) {
    if (row < 0 || row >= rows || col < 0 || col >= cols) {
        throw MatrixException("位置"+to_string(row)+","+to_string(col) +"取值位置超出矩阵范围错误");
    }
    data[row][col] = value;
}

// 5. 获取矩阵元素的值
double Matrix::getValue(int row, int col) const {
    if (row < 0 || row >= rows || col < 0 || col >= cols) {
        stringstream ss;//这个可以用<<拼接一堆，更加方便
        ss << "位置(" << row << "," << col << ")超出矩阵范围 " << rows << "x" << cols;
        throw MatrixException(ss.str());
    }
    return data[row][col];
}

// 6. 矩阵加法运算符重载
Matrix Matrix::operator+(const Matrix& other) const {
    if (!isSameDimension(other)) {
        stringstream ss;
        ss << "矩阵加法维度不匹配: " << rows << "x" << cols << " + " << other.rows << "x" << other.cols;
        throw MatrixException(ss.str());
    }
    
    Matrix result(rows, cols);
    for (int i = 0; i <rows; i++) {
        for (int j = 0; j < cols; j++) {
            result.data[i][j] = data[i][j] + other.data[i][j];
        }
    }
    return result;
}

// 7. 矩阵乘法运算符重载
Matrix Matrix::operator*(const Matrix& other) const {
    if(!canMultiply(other)){
         stringstream ss;
        ss << "矩阵乘法法维度不匹配: " << rows << "x" << cols << " x " << other.rows << "x" << other.cols;
        throw MatrixException(ss.str());
    }
     Matrix result(rows, other.cols);
     for (int i = 0;i<rows ;i++){
        for(int j=0;j<other.cols;j++){
            for(int k=0;k<cols;k++){
                result.data[i][j]+= data[i][k] * other.data[k][j];

            }
        }
     }

     return result;


}
// 8. 输出运算符重载
ostream& operator<<(ostream & os, const Matrix& matrix) {
    os<< "矩阵 " << matrix.rows << "x" << matrix.cols << ":" << endl;
    for (int i = 0; i < matrix.rows; i++) {
        for (int j = 0; j < matrix.cols; j++) {
            os<< matrix.data[i][j] << "\t";
        }
        os<< endl;
    }
    return os;
}

// 9. 获取行数
int Matrix::getRows() const {
    return rows;
}

// 10. 获取列数
int Matrix::getCols() const {
    return cols;
}

// 11. 检查两个矩阵能否相加
bool Matrix::isSameDimension(const Matrix& other) const {
    return (rows == other.rows && cols == other.cols);
}

// 12. 检查两个矩阵能否相乘
bool Matrix::canMultiply(const Matrix& other) const {
    return (cols == other.rows);
}
3.main文件

#include <iostream>
#include <cmath>
#include "matrix.h"
/*m1是2x3 全为1的矩阵 
  m2是2x3 全为2的矩阵
  m4是3x3 全为5的矩阵
*/
int main() {
    try {
        
    std::cout<<"===矩阵创建演示===： "<<std::endl;
    std::cout<<"2x3（全为1）： "<<std::endl;

    Matrix m1(2,3,1);
    std::cout<<m1<<std::endl;
    
    Matrix m2(2,3,2);
    std::cout<<"2x3（全为2）： "<<std::endl;
    std::cout<<m2<<std::endl;
    
    Matrix m4 (3,3,5);
    
    std::cout<<"=== 测试矩阵加法 ===: "<<std::endl;
    
    std::cout<<"m1:"<<std::endl;
    std::cout<<"2x3： "<<std::endl;
    std::cout<<m1<<std::endl;
    std::cout<<"m2"<<std::endl;
    std::cout<<"2x3： "<<std::endl;
    std::cout<<m2<<std::endl;

    std::cout<<"m1+m2："<<std::endl;
    Matrix m3=m1+m2;
    std::cout<<m3<<std::endl;
    
    //尝试乘法：
    std::cout<<"尝试m3xm4"<<std::endl;
    std::cout<<m3*m4<<std::endl;

    //一个3X3的矩阵与2X3的相加抛出异常
    std::cout<<"尝试 m3 + m4 (维度不匹配):"<<std::endl;
    std::cout<<m4+m3<<std::endl;


    //尝试乘法：
    std::cout<<"尝试m3xm4"<<std::endl;
    std::cout<<m3*m4<<std::endl;

    } catch (const MatrixException& e) {
        std::cout << "捕获到异常: " << e.what() << std::endl;
    } catch (...) {
        std::cout << "未知异常" << std::endl;
    }
    return 0;
}
```
## 继承
  
class 子类 : 继承方式 父类
![alt text](image-4.png)
* 公共继承
* 保护继承
* 私有继承
  
  所有类型的继承都不能访问父类的private成员
  1. 公共继承，父类里面的权限是什么就是什么* 私有继

  2. 保护继承，父类的公共和保护都变成保护
  3. 私有，都变成私有，子的子就没办法访问任何事了


### 继承的对象模型

从父类里面继承过来的成员，哪些属于子类的？  

```cpp
    

```




# ROS2

## 代码
1. 以Param文件启动可知性文件
 ros2 run <package_name> <executable_name> --ros-args --params-file <file_name>
   
   例子：
   ros2 run turtlesim turtlesim_node --ros-args --params-file turtlesim.yaml
2.  Understanding action:
    ![alt text](image-5.png)
   ![alt text](image-6.png)

    ros2 action send_goal <action_name> <action_type> <values>  
    例子： 
    ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}"  
    ![alt text](image-7.png)

    ros2 run rqt_console rqt_console
    You can set the default logger level when you first run the /turtlesim node using remapping. Enter the following command in your terminal:
您可以在首次运行 /turtlesim 节点时使用重映射来设置默认的日志级别。在您的终端中输入以下命令：

    ros2 run turtlesim turtlesim_node --ros-args --log-level WARN
    Now you won’t see the initial Info level messages that came up in the console last time you started turtlesim. That’s because Info messages are lower priority than the new default severity, Warn.  

    ![alt text](image-8.png)  

    ![alt text](image-9.png)
3. 记录
        ![alt text](image-10.png)ros2 bag 只能记录来自发布消息的主题中的数据。要查看您系统的主题列表，请打开一个新终端并运行命令：

        ros2 topic list
        /parameter_events
        /rosout
        /turtle1/cmd_vel
        /turtle1/color_sensor
        /turtle1/pose



4. 单个主题的录制 
    To record the data published to a topic use the command syntax:
    要录制发布到主题的数据，请使用命令语法：

    ros2 bag record <topic_name>  

    Before running this command on your chosen topic, open a new terminal and move into the bag_files directory you created earlier, because the rosbag file will save in the directory where you run it.  

    在运行此命令于你选择的主题之前，打开一个新终端并进入你之前创建的 bag_files 目录，因为 rosbag 文件将保存在你运行它的目录中。
    
    Run the command:  运行命令：
    
    ros2 bag record /turtle1/cmd_vel  
    ....
    All requested topics are subscribed. Stopping discovery...  

    Now ros2 bag is recording the data published on the /turtle1/cmd_vel topic. Return to the teleop terminal and move the turtle around again. The movements don’t matter, but try to make a recognizable pattern to see when you replay the data later.
    现在 ros2 bag 正在录制 /turtle1/cmd_vel 主题上发布的数据。回到 teleop 终端并再次移动乌龟。移动轨迹不重要，但尝试形成一个可识别的模式，以便稍后回放数据时能看到。  





5. Record 多个主题   
        ![alt text](image-11.png) 
        -o后面的是记录的文件名
        ![alt text](image-12.png)
        ros2 bag info subset
         
         展示记录文件细节

        ros2 bag play subset
           
        按照文件记录复播

    ![alt text](image-13.png)

## 第二部分 

Basics  

* ROS 工作空间是一个具有特定结构的目录。通常其中包含一个 src 子目录。在这个子目录中，ROS 软件的源代码将被放置。该目录通常以其他方式保持空置。

* colcon 执行源外构建。默认情况下，它将创建以下目录作为 src 目录的同级目录：


     1. build 目录将用于存储中间文件。对于每个软件包，都会创建一个子文件夹，例如在其中调用 CMake。


    2. install 目录是每个软件包将被安装的位置。默认情况下，每个软件包将被安装到单独的子目录中。


     3. log 目录包含有关每次 colcon 调用的各种日志信息。




![alt text](image-19.png)
## ROS 2 包创建与使用
1. ROS 2 包的核心概念  

定义：ROS 2 代码的组织单元，是代码安装、共享、发布的基础，能让他人快速构建和使用你的 ROS 2 工作成果。  

构建相关：依赖 ament 作为构建系统，colcon 作为构建工具；支持 CMake（C++）和 Python 两种官方推荐的构建类型。  

2. ROS 2 包的组成（CMake 类型为例）
最低要求包含以下文件 / 目录，由 ros2 pkg create 自动生成：  

package.xml：包的元数据文件，记录包名、版本、维护者、许可证、依赖等信息。  

CMakeLists.txt：构建配置文件，描述如何编译包内代码、链接依赖等。
src/：  
存放源代码（如 .cpp 文件，含自动生成的示例节点 my_node.cpp）。  

include/<package_name>/：存放 C++ 公共头文件的目录。
![alt text](image-20.png)
ros2 run my_package my_node  # 输出 "hello world my_package package"  
使用


# cpp publisher and subscriber

ROS 2 C++ 发布者与订阅者笔记
一、核心概念
节点：ROS 2 中的可执行进程，通过 ROS 图通信

发布者（talker）：发布数据到指定话题的节点

订阅者（listener）：从指定话题接收数据的节点

话题（topic）：节点间传递消息的通道，发布者和订阅者通过相同话题名称和消息类型通信

二、操作流程
1. 创建包
bash
 进入工作空间src目录  

cd ~/ros2_ws/src
 创建cpp_pubsub包  

ros2 pkg create --build-type ament_cmake --license Apache-2.0 cpp_pubsub
 进入源代码目录  

cd cpp_pubsub/src 


2. 编写发布者节点
下载代码：

bash
wget -O publisher_member_function.cpp https://raw.githubusercontent.com/ros2/examples/humble/rclcpp/topics/minimal_publisher/member_function.cpp
代码解析：

继承 rclcpp::Node 创建 MinimalPublisher 类

构造函数：

创建发布者（指定消息类型 std_msgs::msg::String、话题名 topic、队列大小 10）

设置定时器（每 500ms 触发一次回调）

回调函数 timer_callback()：

创建消息并填充内容（"Hello, world! + 计数器"）

发布消息并打印日志

main 函数：初始化 ROS 2、运行节点、关闭

3. 编写订阅者节点
下载代码：

bash
wget -O subscriber_member_function.cpp https://raw.githubusercontent.com/ros2/examples/humble/rclcpp/topics/minimal_subscriber/member_function.cpp


继承 rclcpp::Node 创建 MinimalSubscriber 类

构造函数：创建订阅者（指定消息类型、话题名 topic、队列大小 10、回调函数）

回调函数 topic_callback()：接收消息并打印日志

main 函数：初始化 ROS 2、运行节点、关闭

1. 配置依赖
package.xml：

填写描述、维护者和许可证信息
添加依赖：

xml
<depend>rclcpp</depend>
<depend>std_msgs</depend>
CMakeLists.txt：

添加依赖查找：  


cmake
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)
添加可执行文件和安装配置：  


cmake
发布者
add_executable(talker src/publisher_member_function.cpp)
ament_target_dependencies(talker rclcpp std_msgs)  


订阅者
add_executable(listener src/subscriber_member_function.cpp)
ament_target_dependencies(listener rclcpp std_msgs)

安装目标
install(TARGETS
  talker
  listener
  DESTINATION lib/${PROJECT_NAME})  

5. 构建与运行
bash  

回到工作空间根目录  

cd ~/ros2_ws

检查依赖
rosdep install -i --from-path src --rosdistro humble -y  



构建包 
colcon build --packages-select cpp_pubsub  


加载环境
source install/setup.bash  



运行发布者（新终端）   
ros2 run cpp_pubsub talker

运行订阅者（另一个新终端，先加载环境）
ros2 run cpp_pubsub listener

发布者和订阅者必须使用相同的话题名和消息类型才能通信

发布者通过定时器周期性发布消息

订阅者被动接收消息并处理

rclcpp::spin() 用于启动节点的事件循环

编译前需正确配置依赖项，确保 package.xml 和 CMakeLists.txt 正确设置
 
 忘记构建 → 忘记源化 → CMake配置错误
