## 单例模式（Singleton）

单例模式是一种常见的设计模式，在 Cocoa 开发中也经常使用。

一个简单的单例模式示例代码如下：

```objective-c
/* Singleton.h */ 
#import "Foundation/Foundation.h"
@interface Singleton : NSObject 
+ (Singleton *)shardInstance; 
@end 
      
/* Singleton.m */ 
#import "Singleton.h" 
static Singleton *instance = nil; 
      
@implementation Singleton 
+ (Singleton *)sharedInstance { 
    if (!instance) { 
        instance = [[super allocWithZone:NULL] init]; 
    } 
    return instance; 
} 
```

Cocoa 库本身在一些地方也使用了单例模式，例如`[NSNotificationCenter defaultCenter]`，`[UIColor redColor]`等。

## 工厂模式（Factory）

## 委托模式（Delegate）

## 观察者模式（Observer）


### 参考资料

* [Objective-C中的单例模式](http://arthurchen.blog.51cto.com/2483760/642536/)

