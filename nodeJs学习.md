#NodeJs study Day1
###模块
编写稍大一点的程序时一般都会将代码模块化。在NodeJS中，一般将代码合理拆分到不同的JS文件中，每一个文件就是一个模块，而文件路径就是模块名。

在编写每个模块时，都有`require`、`exports`、`module`三个预先定义好的变量可供使用。

#### 1、`require`
`require`函数用于在当前模块中加载和使用别的模块，传入一个模块名，返回一个模块导出对象。模块名可使用相对路径（以`./`开头），或者是绝对路径（以`/`或`C:`之类的盘符开头）。另外，模块名中的`.js`扩展名可以省略。如下：foo1至foo4中保存的是同一个模块的导出对象。
> `var foo1 = require('./foo');`
> `var foo2 = require('./foo.js');`
> `var foo3 = require('/home/user/foo');`
> `var foo4 = require('/home/user/foo.js');`  

另外，可以使用以下方式加载和使用一个JSON文件。

> var data = require('./data.json');

#### 2、`exports`    
`exports`对象是当前模块的导出对象，用于导出模块公有方法和属性。别的模块通过`require`函数使用当前模块时得到的就是当前模块的`exports`对象。以下例子中导出了一个公有方法hello。
> exports.hello = function (){ console.log('Hello Sofia!'); }

1. NodeJS是一个JS脚本解析器，任何操作系统下安装NodeJS本质上做的事情都是把NodeJS执行程序复制到一个目录，然后保证这个目录在系统PATH环境变量下，以便终端下可以使用node命令。
2. 终端下直接输入node命令可进入命令交互模式，很适合用来测试一些JS代码片段，比如正则表达式。
3. NodeJS使用CMD模块系统，主模块作为程序入口点，所有模块在执行过程中只初始化一次。
4. 除非JS模块不能满足需求，否则不要轻易使用二进制模块，否则你的用户会叫苦连天。
