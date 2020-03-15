在构建JavaScript语法树时，如果简单一点，可以利用flex/lex做词法分析，然后使用bison/yacc做语法分析生成语法树。也可以利用antrl验证自己对JavaScript词法的精确理解。
例如，我们想要分析下列声明语句：
```javascript
var a = 0;
var aa = 11;
var aaa = 222;
```
为了让问题简单一点，我们使用antrl来进行语法分析，可以使用语法规则：
```
grammar js;
program: statement+;
Id: [a-z]+;
numberLiteral: PositiveNumber;
varIdent: 'var';
statement: varIdent Id '=' numberLiteral ';';
PositiveNumber: DigitLiteral;
fragment DigitLiteral: '0' | [1-9][0-9]*;
WS     : [ \r\t\n]+    -> skip ;
```

运行命令：
```
antlr4 -Dlanguage=JavaScript js.g4
```

这会生成对应的词法分析类、语法分析类以及语法分析过程中的监听类（listener）。一般可通过两种方式去访问AST，除了自动生成的监听类，还可以使用visitor。示例代码如下：
```javascript
var antlr4 = require('antlr4/index');
var ECMAScriptLexer = require('./jsLexer').jsLexer;
var ECMAScriptParser = require('./jsParser').jsParser;
var inputStream = new antlr4.InputStream("var foo = 0;var bar = 2;var hello = 33;");
var lexer = new ECMAScriptLexer(inputStream);
var tokens = new antlr4.CommonTokenStream(lexer);
var parser = new ECMAScriptParser(tokens);
parser.buildParseTrees = true;
var tree = parser.program();
class Visitor {
  visitChildren(ctx) {
    if (!ctx) {
      return;
    }
    if (ctx.children) {
      return ctx.children.map(child => {
        if (child.children && child.children.length != 0) {
          return child.accept(this);
        } else {
          return child.getText();
        }
      });
    }
  }
}
var res = tree.accept(new Visitor());
console.log(JSON.stringify(res));
```

运行结果：
```
[[["var"],"foo","=",["0"],";"],[["var"],"bar","=",["2"],";"],[["var"],"hello","=",["33"],";"]]
```

很简单对吧？根本原因是，antrl彻底把我们跟编译原理隔绝开啦。有兴趣的同学可以继续深入，NFA，DFA，LL(k)，LL(*)，GLR，LALR，CFG，BNF了解下。另外，大部分的基本原理其实很容易理解，但是一旦问题的量级上去，解决难度会呈指数上升，JavaScript完整语法规则中statement规则（解析语句）了解下：


当阅读到这儿时，我希望让亲爱的读者意识到，其实在工作中如果需要利用AST，真心不难，胆子大一点相信自己没问题！现有工具已经帮我们处理掉大部分晦涩难懂的东西啦。

玩耍时间结束，该真正剖析V8实现AST的时候了。当然，V8在解释执行JavaScript时也遵从那些基本的原理。其中scanner用于词法分析成token，然后又有PreParser预解析，Parser解析，最后生成AST。那么问题来了，V8为什么不直接使用现有工具用来生成AST呢？带着这个问题，我们会观察V8实现中的一些有趣点，最终尝试给出该问题的答案。

1. 压缩代码量

  当我们根据ECMAScript.g4生成词法/语法分析器时，仅仅这两个文件的总代码量就将近1万行（针对JavaScript目标语言）。但是，V8通过手动构建词法/语法解析，parsing子目录下核心代码量仅仅大约5500行。虽然这种比较不是很严格，但是我们可以通过分析代码细节，找到一些端倪。

1.1 token常量的定义

在JavaScript中，有很多token常量，比如运算符、关键字、属性访问符等。所有token定义在宏TOKEN_LIST中，具体如下：
#define TOKEN_LIST(T, K)
其中T代表非关键字token定义，K代表关键字token定义。每个token定义包含3类信息：
name - 对应符号名称，为数值类型
string - 对应句法字符串
precedence - 优先级
例如，定义左中括号：
T(LBRACK, "[", 0)
当我们需要为符号名称赋值时，可以这么做：
```c
#define T(name, string, precedence) name,
enum Value : unit8_t { TOKEN_LIST(T, T) NUM_TOKENS };
#undefine T
```
这么处理其实非常巧妙，它利用编译器自动对枚举类型赋值这一特性设置符号名称的数值，同时符号总数也能在编译时计算。

1.2 ParseBase解析器父类

ParseBase是Parser和PreParser的父类，它采用了curiously recurring template pattern（CRTP）设计模式，也就是把派生类作为基类的模板参数，形如：
```C++
class V8_EXPORT_PRIVATE Parser : public NON_EXPORTED_BASE(ParserBase<Parser>) {
    // ...
}
class PreParser : public ParserBase<PreParser> {
    // ...
}
```
一般情况下，基类是意识不到派生类的，为了让基类访问派生类的功能，我们一般采用虚函数的方式，也就是所谓的动态绑定。CRTP模式则可以在编译时调用派生类方法，同时也避免了虚函数表的开销。我们注意到ParserBase完全没有使用virtual函数。另外，ParseBase用到语法元素也依赖于其派生类，但是对于Parser和PreParser而言，语法元素的作用有很大差异，基本没有共性；例如，对于Parser来说，它需要生成AST树并据此生成机器码，所以语法元素都是AstNode的派生类。对于PreParser来说，语法元素主要是用于语法检查，所以它们会简单很多。所以CRTP模式帮助ParseBase省掉了很多“多态”的无用样板代码。

```c++
using Types = ParserTypes<Impl>; // Impl为派生类型
using BlockT = typename Types::Block;
```

ParseBase负责纯粹的语法解析，Parer和PreParser负责错误检测上报、AST生成等。PreParser的主要职责？PreParse除了验证语法是否正确，它如何加速Parser？

2. 内存分配优化

对于句法token的识别，所有扫描器的基本思路都差不多，就是把一个一个字符聚合成一些最原始的有有意义的小片段，比如关键字、名称、数字、字符串以及操作符，并且记住每个token的位置信息（解析出错时有用），还会去除一些注释块以及对语法解析无效的字符。但是，V8对解析生成的token做了优化，它只保存三个token：current、next、next_next。而antlr4为了灵活性，既支持token往前看、往后看，还可以随机看，所以它需要把所有token都存下来。

Zone
ZoneObject重载了new操作符，以便在Zone上分配内存。AstNodeFactory用于创建AstNode对象，它初始化时，会包含一个专有Zone。这样的话，由AstNodeFactory创建的AstNode都由同一个Zone管理。其实，AstNode是ZoneObject的子类。这里面有一个技术点，叫user-defined placement allocation functions。也就是在调用new创建对象时，并不会重新分配内存，而是在指定的内存地址处直接初始化对象。new的函数签名如下：
```c++
void* operator new  ( std::size_t count, user-defined-args... );
void* operator new[]( std::size_t count, user-defined-args... );
void* operator new  ( std::size_t count,
                      std::align_val_t al, user-defined-args... ); // (since C++17)
void* operator new[]( std::size_t count,
                      std::align_val_t al, user-defined-args... ); // (since C++17)
```
一细查，发现C++的内存分配函数远比经常使用的要复杂，最常用的形式：
```C++
// replaceable allocation functions
void* operator new  ( std::size_t count );
void* operator new[]( std::size_t count );
void* operator new  ( std::size_t count, std::align_val_t al ); // (since C++17)
void* operator new[]( std::size_t count, std::align_val_t al ); // (since C++17)
```
还有replaceable non-throwing allocation functions、non-allocating placement allocation functions、class-specific allocation functions以及class-specific placement allocation functions。
Zone通过AccountingAllocator进行内存占用量进行统计，Zone利用单链表管理内存块，每一个单链表节点叫做Segment。Segment最小8KB，最大32KB。每个Zone最多占用256MB。Zone的内存分配策略是，一开始至少分配8KB，如果内存不足会以指数级快速增长到64KB，之后内存不足时，以32KB线性增长。但是，如果强行分配超过32KB的空间，怎么办？只要内存占用量没有达到阈值，则根据请求size精确分配内存；否则，请求会失败。

另外，Scope也是通过Zone进行管理的，我们会在后面详细介绍它。

3. 解析

比如符号<，正常作为运算符时，可能情况为<、<=、<<、<<=。但是，如果JavaScript内嵌在HTML文档中时，<!--也是合法的，它代表注释。

4. 预解析

PreParser

5. AST需要包含特定信息

不同工具生成的AST对比

6. 性能优化

6.1 使用gperf生成针对关键字的“完美”哈希

通过gperf生成关键字的hash，并且它保证不会存在哈希冲突，极大提升关键字比较效率。gperf号称完美哈希，那可能会有人问，难道世间真存在这样的hash函数能完全避免冲突？答案当然是否定的！但是，如果我们知道了所有待哈希的字符串集合，完美哈希的确存在。如果对“ minimal perfect hash function”感到好奇，可以参考gperf的开发文档。

6.2 控制是否在主线程解析js代码

parsing_on_main_thread_


接下来，我们来分析一下ParseBase执行"纯"解析的流程。

BlockState - 
FunctionState - 继承自BlockState，

如下场景会生成新的Scope：类、eval、函数、模块、脚本、catch子块、代码块、with。Scope的字段ScopeType标示其类型，定义如下：

```C++
enum ScopeType : uint8_t {
  CLASS_SCOPE,     // The scope introduced by a class.
  EVAL_SCOPE,      // The top-level scope for an eval source.
  FUNCTION_SCOPE,  // The top-level scope for a function.
  MODULE_SCOPE,    // The scope introduced by a module literal
  SCRIPT_SCOPE,    // The top-level scope for a script or a top-level eval.
  CATCH_SCOPE,     // The scope introduced by catch.
  BLOCK_SCOPE,     // The scope introduced by a new block.
  WITH_SCOPE       // The scope introduced by with.
};
```

Scope的关键字段如下：

```C++
class V8_EXPORT_PRIVATE Scope : public NON_EXPORTED_BASE(ZoneObject) {
    // Scope树形结构
    Scope* outer_scope_;
    Scope* inner_scope_;
    Scope* sibling_;

    // Scope内的变量声明
    VariableMap variables_;
    base::ThreadedList<Variable> locals_;
}
```
其中，variables_是变量名和其对应Variable对象之间的键值对，locals_是Scope中变量列表。

Scope有三个子类：

DeclarationScope - 区分变量所在的存储空间，可存放的空间定义在VariableLocation中：

```c++
enum VariableLocation : uint8_t {
    UNALLOCATED, // 变量还未分配空间
    PARAMETER, // 堆栈的参数区
    LOCAL, // 堆栈的局部变量区
    CONTEXT, // 堆上的上下文对象中，通过索引定位变量
    LOOKUP, // 堆上的上下文对象中，通过名称定位变量
    MODULE // 模块的导出表中
};
```

ModuleScope - 继承自DeclarationScope，它增加了对import/export变量声明的支持。注意，import/export变量存储在模块的export table中，这点与其他变量不同。

ClassScope - 支持私有属性声明，私有属性存放在结构体RareData的private_name_map中，其定义如下：

```c++
struct RareData : public ZoneObject {
    UnresolvedList unresolved_private_names;
    VariableMap private_name_map;
    Variable* brand = nullptr;
  };
```

在解析过程中，会构建Scope以便正确识别变量；JavaScirpt最终执行时，其运行时上下文其实也会利用到Scope的信息，那这是怎么做到的呢？

答案在于ScopeInfo。