# 0. 准备工作

本项目是基于 [Mirai HTTP API](https://github.com/mamoe/mirai-api-http) 的，所以在使用之前请先按照其 README 文件中给出的步骤配置好插件，确认运行正常以后再进行下面的操作。

配置好插件以后就可以克隆本项目尝试编译了，在编译之前请确认好本项目依赖的各个外部库是否正确安装。项目中的 `main.cpp` 中只有几行代码，用来测试包含文件目录是否正确以及是否能够成功编译。如果编译通过了就可以继续下面的部分了。

# 1. 来写一个人类本质 bot

众所周知，人类的本质是复读机（确信）。下面作为示例我就来一步一步地使用 Mirai++ 实现一个复读 bot。先找到 `/project/app/main.cpp`，可以看到里面有几行默认的代码，我们就从这里出发。

```cpp
#include <mirai/mirai.h>

int main()
{
    // Insert code here...
    return 0;
}
```

Mirai HTTP API中几乎所有的操作都需要通过一个有效的 session 来发起，在Mirai++ 中 `Session` 类就是对此的抽象。使用前面在配置插件时候设置的 auth key 以及 bot 的 QQ 号来创建一个 session。**注意要先在 Mirai Console 当中登录 bot 的 QQ**，Mirai++ 不提供（也无法提供）登录的接口。

```cpp
mirai::Session sess(/* auth key */, /* QQ */);
```

虽然也可以通过 HTTP 轮询的方法获取事件以及消息（使用 `fetch` 以及 `peek` 系列函数），~~但是为了少写几行代码~~我们这里使用 WebSocket 来接受并且处理消息。在 Mirai HTTP API 的设置当中确实有 WebSocket 的开启和关闭的选项，但是 API 作者也有强调过不要在那个设置文档里面进行全局的设置，建议对单个的 session 进行设置。所以接下来我们就调整本 session 的设置，开启 WebSocket。在 Mirai++ 库中，有些函数的某些参数是可选的（类型为 `utils::OptionalParam<T>`），这些可选参数可以使用默认构造（使用默认初始化 `{}` 或者空指针 `nullptr` 来初始化）来表示空值。比如 session 设置（`Session::config`）中有两个参数：第一个参数为缓存大小，这里我们不希望改动所以采用默认值；第二个参数为是否开启 WebSocket，因为我们要开启所以传递 `true` 值。

```cpp
sess.config({}, true);
```

开启了服务端以后接下来就要开启我们这边的 WebSocket 客户端了。

```cpp
sess.start_websocket_client();
```

WebSocket 开启了以后我们就可以开始处理消息了。要接收消息并处理的话，我们应该使用 `Session::subscribe_messages` 函数来开启一个连接。这个函数接受两个参数，第一个为收到消息以后的回调函数，第二个为执行产生异常时的异常处理函数。本项目使用了一些现代 C++ 的方法和范式，利用现代 C++ 的特性我们可以让代码变得更简洁，比如这里的回调函数我们可以就地写一个 lambda 表达式而不用大费周章地写一个 C++03 式的 functor。如果对现代 C++ 特性不熟悉的话现在是时候去补一补课了。

Mirai++ 也提供了一些比较方便的函数和类，比如这里的异常处理函数我们可以直接使用将所有异常的信息输出到控制台里的 `error_logger`。（注：`Session::subscribe_*` 一类函数是有返回值的，它们返回一个表示 WebSocket 连接的类型为 `Connection` 的对象的引用，若要在后面手动关闭连接，可以将这个返回值保存下来。这里我们不需要手动关闭连接，所以可以不保存这个连接，让 `sess` 被销毁时自动关闭。）

当然最后为防止程序直接结束，我们可以加上一行代码让控制台等待我们按回车时再关闭程序。

```cpp
sess.subscribe_messages([&](const mirai::Event& event)
{
    // Insert code here...
}, mirai::error_logger);
std::cin.get();
```

接下来我们就要实现回调函数的函数体了。在 Mirai++ 中，接收到的消息连同其他事件类型被统称为“事件”，具有 `Event` 类型。`Event` 类型其实是一个 `std::variant` 的包装，这里我们先查询接收到的消息是不是我们想要的类型，之后再对消息进行处理。

```cpp
if (event.type() != mirai::EventType::group_message) return;
const auto& e = event.get<mirai::GroupMessage>();
// const auto& e = event.get<mirai::EventType::group_message>(); 也是可以的
// 接下来处理消息 e
```

查询消息是否是想要的类型的方式不止一种，还可以用 `Event::get_if` 函数获得一个指针，若得到的是空指针就说明该事件不是想要的类型。

```cpp
if (auto ptr = event.get_if<mirai::GroupMessage>()) // 同上，get_if 的参数也可以用枚举类型
    // 接下来处理 ptr 指向的消息
```

获得了我们想要的群消息事件以后，我们就可以处理消息了。消息本身的具体结构请直接打开消息结构的头文件查阅。因为我们要做的是一个人类本质 bot，所以这里不用对消息进行什么检查，直接使用 `Session::send_group_message` 函数原样发送到消息所在的群里就好了。

```cpp
sess.send_group_message(e.sender.group.id, e.message.content);
```

至此，我们的复读机 bot 就写好了。是不是比想象中的简单？编译运行起来试试看吧！

下面就是这个例子的完整代码：

```cpp
#include <mirai/mirai.h>

int main()
{
    mirai::Session sess(/* auth key */, /* QQ */);
    sess.config({}, true);
    sess.start_websocket_client();
    sess.subscribe_messages([&](const mirai::Event& event)
    {
        if (event.type() != mirai::EventType::group_message) return;
        const auto& e = event.get<mirai::GroupMessage>();
        sess.send_group_message(e.sender.group.id, e.message.content);
    }, mirai::error_logger);
    std::cin.get();
    return 0;
}
```

# 2. 等等，你刚刚撤回了什么？

上一个例子中我们讲述了消息处理的方法，在这个例子中我们对其他事件进行处理，在前一节代码的基础上为我们的 bot 增加一个防撤回的功能。

程序的大致结构都是一样的，像初始化的代码什么的也都是完全一致的。不过这次我们需要对非消息的事件进行处理，所以这次我们使用 `Session::subscribe_all_events` 函数来接收事件。

```cpp
sess.subscribe_all_events([&](const mirai::Event& event)
{
    if (event.type() != mirai::EventType::group_message) return;
    const auto& e = event.get<mirai::GroupMessage>();
    sess.send_group_message(e.sender.group.id, e.message.content);
}, mirai::error_logger);
```

现在我们有两种事件需要处理了，如果对每一种要处理的事件类型（在我写这段文字的时候一共有27种，以后只能更多）都用 `if` 判断类型，再用 `Event::get` 函数获取事件的话，人大概是会疯掉的吧……当然我们是有别的办法的，`Event` 类提供了 `dispatch` 函数用来对不同的事件类型进行分发。`Event::dispatch` 接受一个回调函数，若事件的类型跟这个回调函数的参数类型匹配的话，这个函数就会被调用，否则将无事发生。

```cpp
sess.subscribe_all_events([&](const mirai::Event& event)
{
    event.dispatch([&](const mirai::GroupMessage& e)
    {
        // 这里是处理群消息的代码，负责人类本质
        sess.send_group_message(e.sender.group.id, e.message.content);
    });
    event.dispatch([&](const mirai::GroupRecallEvent& e)
    {
        // 这里是处理群消息撤回事件的代码，接下来实现防撤回功能
    });
}, mirai::error_logger);
```

（注：如果有喜欢用 C++14 的泛型 lambda 表达式的同学这里可能会不愿意了，因为泛型的 lambda 可以接受任何类型的参数，这样就不能起到分离不同事件类型的作用了。不过这种问题我在设计 Mirai++ 接口的时候也是有考虑过的，如果想用泛型 lambda 同时又想只处理特定种类的事件的话，可以指定 `dispatch` 函数的第一个模板类型参数，如下例：

```cpp
event.dispatch<mirai::GroupMessage>([&](const auto& e)
{
    // lambda 函数体的实现
});
```

这样就可以只处理单独的类型了。）

要实现防撤回的话当然是可以直接把这条被撤回消息的内容原样不动复读一遍的，不过这样好像没有什么针对性啊……我们不如直接引用回复那条被撤回的消息让他更尴尬（问题发言）。在处理群消息撤回事件的 lambda 表达式的函数体里面加上这一行：

```cpp
sess.send_group_message(e.group.id, u8"不许撤回", e.message_id);
```

可以看到这次调用消息发送函数时使用了 3 个参数，当发送的消息是对某一条消息的回复的时候就可以使用这第 3 个参数标明要回复的消息的 ID。同时也注意到这里的第 2 个参数并不是 `Message` 类型的对象而是一个字符串。因为大量的消息可能都是纯文本消息，所以 Mirai++ 提供了这种方便使用的函数重载，在发送消息时候如果是纯文本可以直接用字符串。

一定要注意，发送和接收的消息的编码都是 UTF-8 编码，所以如果想要发中文出去的话字符串一定要使用 `u8"..."` 注明是 UTF-8 编码的字符串。另外代码本身的编码也需要保存为 UTF-8 以防万一。如果想要把接收到的消息打印到控制台里面，Mirai++ 也提供了 `utils::utf8_to_local` 函数来转换编码，反方向的函数也有提供。

至此防撤回的功能就这样用四行代码 ~~（有两行都是大括号，所以这难道是大括号不换行人的胜利吗）~~ 解决了！编译运行一下看看你的 bot 有没有做好撤回警察的工作？

下面是到这里为止的完整代码：

```cpp
#include <mirai/mirai.h>

int main()
{
    mirai::Session sess(/* auth key */, /* QQ */);
    sess.config({}, true);
    sess.start_websocket_client();
    sess.subscribe_all_events([&](const mirai::Event& event)
    {
        event.dispatch([&](const mirai::GroupMessage& e)
        {
            sess.send_group_message(e.sender.group.id, e.message.content);
        });
        event.dispatch([&](const mirai::GroupRecallEvent& e)
        {
            sess.send_group_message(e.group.id, u8"不许撤回", e.message_id);
        });
    }, mirai::error_logger);
    std::cin.get();
    return 0;
}
```

# 3. !ping pong!

在你的群友被这人类本质 bot 的无差别复读惹恼之前我们还是来改一下这一段代码吧。这次我们要实现的是一个用来检测延迟的功能，当有人发送“!ping”的时候，让 bot at 那个人并用“pong!”作为回应。之前的两个功能都并没有涉及到对消息内容的处理，这次的例子就来填补这个空白。

Mirai HTTP API 发来的消息是以消息链的形式构成的，消息的不同部分（图片，文字，at消息等）串接起来形成一整条消息。在 Mirai++ 中，消息段是用 `Segment` 类来表示的，它跟 `Event` 类一样，也是在很多不同类型组成的联合体上的一个包装。整个一条消息由很多消息段构成，对应的类型就是 `MessageChain`（其实就是 `vector<Segment>` 的别名）。如果又要像 `Event` 那样对每一段消息都进行分发的话估计用户真的要掀桌了，所以 Mirai++ 提供了一个在 `MessageChain` 上面的包装 `Message` 类。没错，这个消息类终于出现了。`Message` 类提供了很多帮助处理消息的成员函数。它可以从消息链、单独消息段、字符串等类型构造，可以使用我们熟悉的 `==` 以及 `!=` 运算符来判断是否相等，也可以用 `+` 和 `+=` 运算符来连接多条消息。

说了这么多，其实比较繁琐的工作都已经在 Mirai++ 库内部实现了，真正实现这一节功能的代码仍然只有短短几行：

```cpp
if (e.message.content == "!ping")
{
    const auto msg = mirai::Message(mirai::msg::At{ e.sender.id }) + " pong!";
    sess.send_group_message(e.sender.group.id, msg);
}
```

这里先构造了一条消息仅包含一个 @ 消息段，之后又在后面连接了一段纯文本消息段“pong!”，最后将这条消息发送给对应的群。

至此的完整代码如下：

```cpp
#include <mirai/mirai.h>

int main()
{
    mirai::Session sess(/* auth key */, /* QQ */);
    sess.config({}, true);
    sess.start_websocket_client();
    sess.subscribe_all_events([&](const mirai::Event& event)
    {
        event.dispatch([&](const mirai::GroupMessage& e)
        {
            if (e.message.content == "!ping")
            {
                const auto msg = mirai::Message(mirai::msg::At{ e.sender.id }) + " pong!";
                sess.send_group_message(e.sender.group.id, msg);
            }
        });
        event.dispatch([&](const mirai::GroupRecallEvent& e)
        {
            sess.send_group_message(e.group.id, u8"不许撤回", e.message_id);
        });
    }, mirai::error_logger);
    std::cin.get();
    return 0;
}
```

# ?. The list goes on

我对 Mirai++ 使用的说明大概就到这里了，以后我可能还会添加更多的范例，也有可能就不添加了。不过我觉得我在代码中的注释文档已经做得够详尽了，如果想了解更多的关于 Mirai++ 库的使用方法可以打开那些头文件看一看说明。接下来的故事，花样层出的功能，就要由您来续写了。

感谢您使用 Mirai++！