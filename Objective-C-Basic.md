## 类与对象

### 类的方法

OC中的方法只要声明在@interface里，就可以认为都是公有的。实际上，OC没有像Java，C++中的那种绝对的私有及保护成员方法，仅仅可以对调用者隐藏某些方法。

声明和实现都写在@implementation里的方法，类的外部是看不到的，也可以用如下语法来声明私有方法：

```objective-c
//AClass.h
@interface AClass : NSObject

-(void)sayHello;

@end

//AClass.m
@interface AClass(private)

-(void)privateSayHello;

@end

@implementation AClass

-(void)sayHello {
    NSLog(@"Hello");
}

-(void)privateSayHello {
    NSLog(@"Private Hello");
}
```

这种方法实际上是通过 Category 来进行方法的隐藏，同样也只是隐藏而已，没有做到完全

### 参考资料

* [10个Objective-C基础面试题，iOS面试必备](http://www.oschina.net/news/42288/10-objective-c-interview)