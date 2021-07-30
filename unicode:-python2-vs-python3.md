现已全部放弃 Python2 支持
----------------------

unicode，这估计是python2和python3之间最大的区别了。也是python程序兼容 python2/3最大的课题了。

* **为什么用python2跑起来会出现‘Non-ASCII character’ 这个错误？**

     python3默认使用unicode去解析python源代码，而python2不是。

     于是就有了：[PEP-0263](https://www.python.org/dev/peps/pep-0263/)

     在文件的头部加一个标记，告诉解析器用哪个codec去解析源代码。

* **为什么程序在python3跑的好好的，但是python2跑起来就出现UnicodedecodeError?**

     python3 中 `"字符串"` 是`<class 'str'>`类型，但实际是 unicode 化的 `<str>`

     而python2中 `"字符串"` 则是 `<type 'str'>`, 仅是`<str>`

     所以必须在字符串之前加一个`u`，强调字符串是 unicode

     这样python2，`u'字符串'` 是 `<type 'unicode'>`

     python3中仍然是 ` <class 'str'>`

* **还有些地方python3好好的，但是python2是乱码，甚至是UnicodedecodeError？**

     这时候就要注意python2 string的类型了，到底是`<type 'unicode'>`还是`<type 'str'>`

     对于`xxx.decode` 产生的类型都是`<type 'unicode'>` 

     那么有时候函数需要接收`<type 'str'>`那么传递`<type 'unicode'>` 类型就很可能出现乱码

     反之一样。

* **总结：**

     python3里面的string 都是`<class 'str'>`

     而python2就可能是`<type 'unicode'>`， `<type 'str'>`

     所以对于 strcat，参数传递就得小心操作了。

