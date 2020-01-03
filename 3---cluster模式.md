之前的文章中，我们已经分析了Node.js是怎么处理HTTP请求的，它仅仅用到了单进程模型。那怎么让web应用扩展到多进程模型，以便充分利用服务器硬件资源？答案是cluster。

首先，来一段典型的Node.js主从服务器代码：

```javascript
const cluster = require('cluster');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster) {
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
} else {
  require('http').createServer((req, res) => {
    res.end('hello world');
  }).listen(3333);
}
```
主从模型包含一个主进程（master）和多个从进程（worker），主进程负责接收连接请求，以及把单个的请求任务分发给从进程处理；从进程的任务就是不停响应用户请求，直至进入等待状态。如图3-1所示。

![1.png](https://github.com/zhenglong/NodeJS-internal/blob/master/3-1.PNG?raw=true)

围绕这段代码，本文希望讲述清楚几个关键问题：
1. 从进程是如何被创建出来的；
2. 如果指定端口已经被一个进程监听，其它进程尝试重复监听该端口时本应该会报错（EADDRINUSE，即端口已被占用）；那么，Node.js是如何做到多进程监听同一段的？
3. 生产环境中，怎么提升Node.js进程的可用性？


# 进程fork是如何完成的？
每个从进程对应一个Worker对象，它有如下状态：none、online、listening、dead、disconnected

ChildProcess主要提供进程的创建（spawn）、销毁（kill）以及进程句柄引用计数管理（ref与unref）。在对Process对象进行封装之外，它自身也处理了一些细节问题。例如，在方法spawn中，如果需要主从进程之间建立IPC管道，则通过环境变量NODE\_CHANNEL_FD来告知从进程该管道的文件句柄（fd），这一环境变量会在下面用到。

cluster.fork的主要执行流程：

1. 调用child\_process.spawn

2. 创建ChildProcess对象，并初始化其_handle属性为Process对象；Process是process\_wrap.cc中公布给JavaScript的对象，它是对libuv提供的进程创建功能的封装。

3. 调用_handle的方法spawn，它实际上会调用libuv的方法uv\_spawn

从进程初始化的不同点：
1. 因为从进程的环境变量中有NODE\_CHANNEL_FD，所以在bootstrap_node.js中，会调用process.setupChannel；

2. 调用child\_process.\_forkChild；

3. 调用internal\child\_process.setupChannel，在子进程的process对象上监听internalMessage消息，在process上添加方法send和\_send，其中send只是对\_send方法的封装。\_send负责合成内部消息格式，例如指定message.cmd为NODE_HANDLE，然后把message写入管道。

父进程创建了管道，通过环境变量NODE\_CHANNEL_FD传递给从进程，并且会监听从进程的internalMessage消息，同时使用ipc管道发送消息。

原来，在internal\child\_process的方法spawn中，父进程会调用setupChannel方法，在从进程对应的ChildProcess实例上设置ipc管道的读写方法，这样主进程就可以和多个从进程通过指定管道交互了。多进程都从同一管道读取数据时，每个进程是否相互独立？

怎么调用channel.onread的：

1. StreamBase::EditData回调onread

1. StreamWrap::OnReadImpl调用StreamWrap::EditData

1. StreamWrap的构造函数会调用set_read_cb设置OnReadImpl

1. StreamWrap::set_read_cb设置属性StreamWrap::read_cb_

1. StreamWrap::OnRead中引用属性read_cb_

1. StreamWrap::ReadStart调用uv_read_start时传递Streamwrap::OnRead作为第3个参数：

```c
int uv_read_start(uv_stream_t* stream, uv_alloc_cb alloc_cb, uv_read_cb read_cb)
```



涉及到的类图如下：

![class-diagram](https://github.com/zhenglong/NodeJS-internal/blob/master/3-3.PNG?raw=true)


IPC channel实现细节？
windows named pipe / UNIX domain socket
消息通信的格式

为什么要有handleConversion？
在非托管句柄对象和JavaScript中的TCP对象之间互转。

message字段分析

|名称|描述|
|-----------------|------------|
|cmd|取值：NODE\_HANDLE、NODE_HANDLE_ACK、NODE_CLUSTER|
|type|取值：net.Socket、net.Server、net.Native、dgram.Socket、dgram.Native|
|msg||

## 进程终止

当我们运行Node.js主从服务器代码时，这实际上会额外生成与CPU核数相同的从进程数。当我们按住ctrl+c终止主进程时，从进程也自动退出了。这是怎么回事？
通过Process Explorer我们发现，主从进程属于同一个进程组，并且主进程时改组的首领进程（process group leader）。如果我们希望从进程完全独立于主进程运行，可以指定child\_process.spawn的第三个参数 **detached: true** 。更进一步地说，uv\_spawn的参数options（类型为uv\_process\_options\_t），其flags属性可以指定为UV_PROCESS_DETACHED，创建的子进程就会成为一个新进程组的首领，当父进程退出时，它还能继续运行。
注意，调用cluster.fork时，我们并不能指定detached选项，因此，当主进程退出时，从进程也会自动退出。并且大部分情况下我们也确实希望如此。

# 主从进程模型

handle是具体怎么处理的？

queryServer具体做了什么？
master会注册worker进程的internalMessage消息；如果hanles中没有相应的key，则创建handle（RoundRobinHandle/SharedHandle）。
注意，masterInit和workerInit都定义了变量handles

问题：为什么worker可以监听同一端口？
因为在net.Server的方法listen中，如果是master，则执行正常的监听流程；如果是worker进程，则会调用cluster.\_getServer，该方法实际上会向自身进程发起消息queryServer，而不是真正监听端口。
参考masterInit中send方法：
function send(worker, message, handle, cb) markdown{
  return sendHelper(worker.process, message, handle, cb);
}

参见workerInit中sender方法：
function send(message, cb) {
  return sendHelper(process, message, null, cb);
}

问题，如果标识当前进程是master还是worker？
通过process.env.NODE\_UNIQUE_ID来检测当前进程是否为worker；否则，就是master。在调用child_process.fork时，可以指定进程启动时的环境变量。

如何高效利用服务器CPU，是web应用设计的目标之一。具体是指：
1. 有效利用多核
2. 提高CPU处理实际业务代码的时间占比，避免线程调度、上下文切换、垃圾回收等占用过多CPU资源

handle是如何具体发生作用的

真正的句柄保存在RoundRobinHandle/SharedHandle中的handle属性上。
RoundRobinHandle：
master进程在创建它时，通过net.createServer初始化this.server。一旦server完成监听（listen）调用，就会把this.handle实际指向this.server.\_handle，然后销毁this.server。之后，所有与绑定端口的交互都通过this.handle完成。

RoundRobinHandle.prototype.add的参数send
有传递3个参数：err，reply, handle

对于每一个监听端口，都有唯一的一个RoundRobinHandle实例，所有worker进程都会被添加到它里面，保存在this.all里面。this.all是（worker.id，worker)的键值对。
this.handles是所有当前激活的连接套接字句柄，需要把它们分发给空闲的worker进程去处理。
当master进程监听端口完成之后，会调用this.handoff，如果当前没有客户端连接该端口，则把worker实例加入this.free中；如果有，则发送消息newconn。worker会不断调用handoff从this.handles中取待处理的连接请求，直到worker进程自己退出或者this.handles为空。如果当前没有待处理的连接请求，在worker把自己加到this.free列表中。如果worker没有成功处理某个连接请求，则再次把该连接分配给其他worker。
master下后面的连接分发是通过this.handle.onconnection回调完成，实际调用this.distribute。

# 怎么确保服务一直可用？相关日志分析，了解进程管理细节

## 开机启动
systemd&upstart

## 进程的调试


实现相关的所有文件：
## child_process.js

原生的spawn_sync是进程操作的同步版本。

## cluster.js

Worker对象是对process对象的包装，SharedHandle包含了一个套接字句柄，也包含了共享该句柄的所有Worker对象。
Worker公布的方法：
state：online、listening，
id，
process - 指向进程对象，
suicide属性 - 在断开连接之后是否自动退出，
kill - 也就是调用destroy，
send - 调用process的sender方法，
isDead - exitCode或signalCode非空，
isConnected - connected属性，
disconnect - 在masterInit中被添加，
destroy - 在masterInit中被添加


SharedHandle的重要属性：
只有当schedulingPolicy没有显式指定为rr时，或者对于udp协议族时才被使用
key - 唯一标识符，
workers - 访问handle的所有worker，
handle - 指向共享的套接字句柄，通过dgram.\_createSocketHandle或net.\_createServerHandle创建，
errno，
add - 添加worker，
remove - 删除worker。

RoundRobinHandle：
不使用SharedHandle之外，也是主要的形式；也就是经典的主从模式，master接受连接，以rr的方式在worker中处理。
key - 唯一标识符，
all - 是所有关联的worker集合，以worker.id作为集合，
free - 所有释放掉的worker列表，
handles - 是服务器套接字的句柄，
handle - 与handles什么关系，
server - 通过net.createServer创建，
add -，
remove - ，
distribute - 负责把handle分发到free列表中，
handleoff - 执行具体的分发，向worker.process发起消息{act: 'newconn', key: this.key}。

接下来最重要的就是masterInit和workerInit
masterInit：
对cluster添加了方法：setupMaster、fork、disconnect

workerInit：
对cluster添加了方法：\_setupWorker、\_getServer
对Worker添加了方法：disconnect、destroy

内部消息的act：
online、queryServer、listening、exitedAfterDisconnect、close
newconn、disconnect

在实际调用shared或rr时，是根据handle是否为空。
shared；共享监听套接字
rr：master在多个worker之间分发handle

## internal/child_process.js

uv也提供了对进程创建的封装
ChildProcess是一个JavaScript对象，是内部对象，它的_handle指向Process对象。
Process是C++代码通过process_wrap公布给js的对象
ChildProcess的进程相关的方法比如spawn是调用_handle上对应的方法，例如spawn，kill，ref，unref。另外，在调用spawn时，需要建立父子进程之间的管道。

child_process是公布的api，对ChildProcess又做了一层封装。

## internal/cluster.js
