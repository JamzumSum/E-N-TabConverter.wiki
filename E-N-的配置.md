# 配置工程

在阅读此页之前，你至少应该：
* 下载 E-N-TabConverter 的[源码](https://github.com/YuanWangZhe/E-N-TabConverter/archive/master.zip)
* 能正确打开Visual Studio，知道什么是解决方案，什么是头文件和源文件，能打开项目属性页
* 知道什么是路径，如何查找路径；知道什么是环境变量以及如何设置它

## 目录

* OpenCV的配置
  * [环境变量的设置](11)
  * [引用目录](12)
  * [库目录](12)
  * [附加依赖项](13)
* tinyxml2的配置
  * [引用目录](12)
* [杂项](30)
  * [CRT_SECURE_NO_WARNINGS](31)
  * [defaultCSV](32)

### 步骤

#####   配置环境变量

  1. 在系统变量中添加变量`OPENCV_DIR`，值为`...\E-N TabConverter\OpenCV\opencv\build\x64\vc15`，
      即下载源码中对应的位置.
  2. 修改系统变量`Path`，新建项`%OPENCV_DIR%\bin`.
  3. 注销系统（可选）

#####   在项目中添加引用目录和库目录

  1. 打开项目，进入项目属性页。平台`X64`，配置选择`所有配置`
  2. 点击`VC++目录`项.
  3. 点击`包含目录`，点击右侧出现的下拉箭头，选择`<编辑...>`
  4. 添加四行路径：

        ...\\E-N TabConverter\\OpenCV\\opencv\\build\\include
        ...\\E-N TabConverter\\OpenCV\\opencv\\build\\include\\opencv
        ...\\E-N TabConverter\\OpenCV\\opencv\\build\\include\\opencv2
        ...\\E-N TabConverter\\tinyxml2

       都是下载源码中的对应目录.

  5. 点击`确定`关掉对话框，用`3.`中同样的办法打开`库目录`对话框，添加新行

        ...\\E-N TabConverter\\OpenCV\\opencv\\build\\x64\\vc15\\lib

  6. 点击`确定`关闭属性页

#####   添加附加依赖项

  1. 打开项目，进入项目属性页。平台`X64`，配置选择`Debug`
  2. 展开`链接器`，点击`输入`子栏目.
  3. 点击`附加依赖项`，点击右侧出现的下拉箭头，选择`<编辑...>`
  4. 添加新项`opencv_world340d.lib`
  5. 点击`确定`关掉对话框，切换配置为`Release`
  6. 用`3.`中同样的办法打开`附加依赖项`对话框，添加新项`opencv_world340.lib`
  7. 点击`确定`关闭属性页

---
在完成上述配置之后，你的IDE应该没有任何报错了。但想要运行程序，尚需以下配置。

### 杂项配置

#####   去除编译警告

  Visual Studio会强制使用一些更安全的函数，但这些函数不符合通用标准。禁用安全警告来使得代码通过编译。

  1. 打开项目，进入项目属性页。平台`X64`，配置选择`所有配置`
  2. 展开`C/C++`，点击`命令行`子栏目.
  3. 在`其他选项`文本框里输入命令`/D_CRT_SECURE_NO_WARNINGS`
  4. 点击`确定`关闭属性页

#####   指定数据文件

  项目包含机器学习模型，运行时必须指定附带的模型数据路径.

  1. 打开项目，打开源文件`eagle.cpp`
  2. 检查宏定义，找到`defaultCSV`，修改为当前位置`...\E-N TabConverter\tData.csv`

---
尝试调试程序：本地调试器用`X64`平台，Debug或Release任选，若能弹出程序窗体即配置成功。


[11]:https://github.com/YuanWangZhe/E-N-TabConverter/wiki/E-N-%E7%9A%84%E9%85%8D%E7%BD%AE#%E9%85%8D%E7%BD%AE%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F
[12]:https://github.com/YuanWangZhe/E-N-TabConverter/wiki/E-N-%E7%9A%84%E9%85%8D%E7%BD%AE#%E5%9C%A8%E9%A1%B9%E7%9B%AE%E4%B8%AD%E6%B7%BB%E5%8A%A0%E5%BC%95%E7%94%A8%E7%9B%AE%E5%BD%95%E5%92%8C%E5%BA%93%E7%9B%AE%E5%BD%95
[13]:https://github.com/YuanWangZhe/E-N-TabConverter/wiki/E-N-%E7%9A%84%E9%85%8D%E7%BD%AE#%E6%B7%BB%E5%8A%A0%E9%99%84%E5%8A%A0%E4%BE%9D%E8%B5%96%E9%A1%B9
[30]:https://github.com/YuanWangZhe/E-N-TabConverter/wiki/E-N-%E7%9A%84%E9%85%8D%E7%BD%AE#%E6%9D%82%E9%A1%B9%E9%85%8D%E7%BD%AE
[31]:https://github.com/YuanWangZhe/E-N-TabConverter/wiki/E-N-%E7%9A%84%E9%85%8D%E7%BD%AE#%E5%8E%BB%E9%99%A4%E7%BC%96%E8%AF%91%E8%AD%A6%E5%91%8A
[32]:https://github.com/YuanWangZhe/E-N-TabConverter/wiki/E-N-%E7%9A%84%E9%85%8D%E7%BD%AE#%E6%8C%87%E5%AE%9A%E6%95%B0%E6%8D%AE%E6%96%87%E4%BB%B6
