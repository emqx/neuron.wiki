# 工业设备数据采集架构设计

## Neuron 2.x IoT connectivity server

<img width="570" alt="connectivity server" src="https://user-images.githubusercontent.com/82565631/162402868-55fe4cae-e901-42f5-8349-ed8fa1a89897.png">

* 正式放弃一些SCADA特有功能，包括警报系统、业务逻辑引擎及以Websockets方式推送数据到页面等。专注于IIoT设备连接;
* 支持同时连接相同或不同协议设备在同一实例，在加上设备或应用之间的讯息路由;
* 北向需要支持更多数据处理应用，包括对Edge X Foundry 支持，工业标准Sparkplug B 支持及统一挂应用如eKuiper等；
* 开源 + 商业授权，拥抱开源

## EMQ 产品矩阵
<img width="775" alt="产品矩阵" src="https://user-images.githubusercontent.com/82565631/162403541-830261bf-6e48-4d22-8ba7-0819dc3508db.png">

## Neuron 2.0 核心基础功能设计

<img width="989" alt="核心基础功能设计" src="https://user-images.githubusercontent.com/82565631/162403730-0c9bf6c8-d125-474c-8bad-a28d034cc460.png">

## Neuron 2.0 总线模式的拓扑结构

<img width="721" alt="总线模式的拓扑结构" src="https://user-images.githubusercontent.com/82565631/162403940-bbac5c4c-9852-4ebe-9a31-db1604330337.png">

* NNG 基础消息库
  * 多线程的 IO 处理和消息处理的异步并发库；
  * 消息路由基于 NNG 提供的高效率消息转发；
  * 消息的发送和接收是线程间通讯；
  * 使用共享 Buffer，没有任何的内存拷贝，具有非常高的效率；
* 功能插件加载机制
  * 所有插件都需要Adapter作为载具；
  * 用户可以根据应用场景的功能需求动态的加载不同功能的插件；
  * 加载不同功能的插件到Adapter，就能得到有不同功能的节点；
  * 每个节点的运行是独立的，当升级一个节点的插件时，不会影响其他节点的运行；
* 各个具体功能的节点
  * 这些节点既可以是内置固有的，如轻量级的 Web Server；
  * 可以是动态增加的，如各种设备驱动；
  * 可以是动态增加的，MQTT 客户端、eKuiper 接口等；
## NNG 基础消息库

<img width="526" alt="消息传输模式" src="https://user-images.githubusercontent.com/82565631/162406146-9d6302be-6cbc-4b04-870a-3dbf098dac14.png">

<img width="558" alt="消息库" src="https://user-images.githubusercontent.com/82565631/162406493-e8a2728d-ba89-43c9-99b3-161fc8affb69.png">

* EMQ是赞助商其中之一，EMQ一些产品也有这个用这库；
* 轻量级消息层，解决重复出现的消息问题；
* 无需Broker，也具有良好的可扩展性；
* 一个多线程的 IO 处理和消息处理的异步并发库，能够充分利用 CPU 的多个核心；
* Neuron选取了pair1传输模式去建立星型消息总线；
* 星型总线这一组织形式，有一个消息路由中心，该消息路由基于 NNG 提供高效率的消息转发；

## Neuron 层次结构图

<img width="492" alt="层次结构图" src="https://user-images.githubusercontent.com/82565631/162413634-6566af40-5fc3-42f8-b64e-e6c058626b63.png">

* 顶层是第三方应用
  * 第三方软件都独立运行，提供应用服务，例如流式引擎，MQTT连接等；
* 中间层是各项功能插件
  * 各项插件只要加载到适配器上，就可提供不同服务，例如Web server、驱动、MQTT等；
* 底层是核心框架构件
  * 最底层就是就NNG基础消息传输库；
  * 各个节点的消息传送都要依赖这库完成，而且提供了基本线程管理、动态库管理、Web server和MQTT函数功能；
  * Neuron base lib是Neuron自身基础库，包括通用函数、日志；
  * 最后是各类型适配器Adapter，包括流式，MQTT连接和驱动连接等；

## Neuron 的 Pipe/Adapter和Plugin设计

<img width="304" alt="截屏2022-04-08 下午5 25 58" src="https://user-images.githubusercontent.com/82565631/162407326-e8c9e4dd-e943-46a8-b151-1728466ba076.png">

```
struct adapter_callbacks{
  int (*response)(adapter* adapter, neu_response_t * resp);
  int (*event_notify)(adapter* adapter, neu_event_notify_t* event);
};

struct plugin_intf_funs {
  neu_plugin_t* (*open)(adapter* adapter);
  int (*close)(neu_plugin_t* plugin);
  int (*int)(neu_plugin_t* plugin);
  int (*uninit)(neu_plugin_t* plugin);
  int (*conﬁg)(neu_plugin_t* plugin, neu_config_t* config);
  int(*request)(neu_plugin_t* plugin, neu_request_t* req);
  int(*event_reply)(adapter* adapter, neu_event_reply_t* reply);
```

* 服务节点会按照tagGroup所设定读取频率去发出设备数据读取命令并执行插件功能(*request)，然后收到数据回覆后执行callback函数功能(*response)，把数据发送到有订阅这些数据节点；
* 如果要新增了一个服务节点，就须要执行插件(*open)跟着(*init)，最后是执行配置(*config)；
* 在删取一个服务节点之前，就须要执行插件(*uninit)然后(*close)；

## Message数据转换的设计

<img width="633" alt="Message 数据转换的设计" src="https://user-images.githubusercontent.com/82565631/162411343-3154c4d2-9a78-4ae8-93fd-6c12badf38bf.png">

* 由于有不同的服务节点，提供应用或驱动服务，但每个节点能处理的数据类型都不同。
* 在 Modbus 协议规格有定义能支持数据类型，在服务节点内把Modbus数据类型转换成 Neuron Unified Data Type。
* 一般北向应用例如 MQTT 或 eKuiper 都会以 JSON 格式去传送消息，而JSON的数据类型只有 boolean, string, number等。
* Neuron Unified Data Type 最后转换成JSON数据类型发送消息。
* 可以看到不同的服务节点所处理数据类型差异很大，所以必须要有一个内在统一数据类型作为中转之用。

## Plugin 两种工作模式

<img width="447" alt="Plugin 的两种工作模式" src="https://user-images.githubusercontent.com/82565631/162411761-b7b1c657-f65d-4bde-a25e-2efce156b9e4.png">

* 每个适配器Adapter都需要独立线程去执行，加载插件也需要另外线程去执行。所以每个服务节点都有两条执行线程；
* 用户将所需要应用或功能插件，加载到适配器就可成为服务节点提供相应服务；
* 一般插件都是以Linux动态库(.so 文件)型式加载到适配器；
* 而且这些插件都支持热插方式，即是在运行时可随时加载或卸载，方便灵活；
* 用户可以根据现场的工作情况动态增加和减少设备驱动的节点，具有良好的可配置性；
* 所以在一般情况下，用户只需要将所需服务在插件里实现就可以，每个插件实现一种服务，这样设计隔离了各个节点之间功能的耦合；
* 如果所需要的应用是由第三方软件提供，这时候需要第三方代理插件作为第三方软件的桥梁；
* 这个桥梁需要按照第三方通讯接口API实现数据交换，同时把挢梁实现在插件里加载到适配器，就可跟第三方软件连接；

## Neuron 集成 eKuiper 协同工作

<img width="323" alt="Neuron 集成 eKuiper 协同工作" src="https://user-images.githubusercontent.com/82565631/162412456-41822263-a41c-41c1-a1d2-9a39974a808c.png">

* eKuiper是由EMQ发起并托管在LF Edge 基金会(Edge X Foundry)，对无限的数据流进行状态分析的软件或者框架；
* 使用 SQL 实现数据处理，内置函数快速处理 IoT，结构与非结构化数据处理；
* Neuron将会默认付带有eKuiper流式处理引擎；
* Neuron和eKuiper集成后，将会是一个功能强大而且非常轻巧的边缘数据流处理器。可对不同工业设备数据源直接进行处理；
* Neuron的数据流和数据库处理和计算基本上已在本地边缘侧完成并且存入回本地数据库；
* Neuron和eKuiper集成方法可参考代理插件模式，eKuiper是独立第三方软件；
* Neuron和eKuiper之间通讯采用NNG pair0作传输方式。数据结构采用JSON格式交换；

## Neuron Manager 的设计

<img width="457" alt="截屏2022-04-08 下午5 55 30" src="https://user-images.githubusercontent.com/82565631/162412680-6e7997ef-a8b5-4760-849e-4c6181059faf.png">

* Plugin manager, 用户可随时动态加载或卸载动态.so文件并登记在插件表成为备选插件；
* Adapter manager，用户可根据插件表格(Plugin table)内说明的插件功能及提供服务去选取所需插件成为新增服务节点，并维护这个节点所有数据标签配置；
* Msg Router manager, 根据数据标签配置，把收到数据消息路由到最终节点；

## 数据标签管理及 Data Tag 设计

<img width="667" alt="数据标签管理及 Data Tag 设计" src="https://user-images.githubusercontent.com/82565631/162412964-1b6a6c79-eebc-4ef5-8a74-98563d48ee07.png">

* DataTag 数据标签是指数据在设备内的位置及属性，属性包括数据名字、类型、起始位置、占用大小及读写功能等；
* tagGroup就是把相同读取频率，例100ms或200ms，打包成一组，所以每一个服务节点都有很多数据标签组，每一组只有一个读取频率；
* 北向应用可以选择订阅那些用户需要的数据标签组，订阅后pipe通适登记在subPipes；
* 插件会按照tagGroup的读取频率去读取设备的数据。读取数据后会发到manager，manager就按照这adapter table，把数据消息路由最终站数据节点；

## Plugin 模式的两种实现方法

<img width="1048" alt="截屏2022-04-08 下午5 58 23" src="https://user-images.githubusercontent.com/82565631/162413166-7b15eaeb-5fdd-4db9-8fe6-ad25354feb84.png">

用户自行编写plugin有两类，第一类半堆叠插件，另一类是全堆叠插件：
* 半堆叠插件只需编写应用层协议，数据规格和提供设备地址的定义。至于底层协议则调用neuron原生通讯库。大部分工业协议可用此方法；
* 全堆叠插件编写则用户需自行加上编写底层通讯库。有非常少部分插件，例如BACnet，原生协议定义已括底层。又或者，用户想重新编写整个协议；






