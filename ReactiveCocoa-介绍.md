ReactiveCocoa是一个将函数响应式编程范例带入Objective-C的开源库

### 概述
ReactiveCocoa由两大主要部分组成：signals (RACSignal) 和 sequences (RACSequence)。

signal 和 sequence 都是streams，他们共享很多相同的方法。ReactiveCocoa在功能上做了语义丰富、一致性强的一致性设计：signal是push驱动的stream，sequence是pull驱动的stream。

### RACSignal
> *  **异步控制或事件驱动的数据源**：Cocoa编程中大多数时候会关注用户事件或应用状态改变产生的响应。

> *  **链式以来操作**：网络请求是最常见的依赖性样例，前一个对server的请求完成后，下一个请求才能构建。

> *  **并行独立动作**：独立的数据集要并行处理，随后还要把他们合并成一个最终结果。这在Cocoa中很常见，特别是涉及到同步动作时。

>  Signal会触发它们的subscriber三种不同类型的事件：

> * 下一个事件从stream中提供一个新值。不像Cocoa集合，它是完全可用的，甚至一个signal可以包含 nil。

> * 错误事件会在一个signal结束之前被标示出来这里有一个错误。这种事件可能包含一个 NSError 对象来标示什么发生了错误。错误必须被特殊处理——错误不会被包含在stream的值里面。

> * 完成事件标示signal成功结束，不会再有新的值会被加入到stream当中。完成事件也必须被单独控制——它不会出现在stream的值里面。

> `一个signal的生命由很多下一个(next)事件和一个错误(error)或完成(completed)事件组成（后两者不同时出现）。`

### RACSequence
> * 简化集合转换：你会痛苦地发现 Foundation 库中没有类似 map 和 filter、fold/reduce 等高级函数。
> Sequence是一种集合，很像 NSArray。但和数组不同的是，一个sequence里的值默认是延迟加载的（只有需要的时候才加载），这样的话如果sequence只有一部分被用到，那么这种机制就会提高性能。像Cocoa的集合类型一样，sequence不接受 nil 值。

> RACSequence 允许任意Cocoa集合在统一且显式地进行操作。

> [Reactive​Cocoa](http://nshipster.cn/reactivecocoa/)
