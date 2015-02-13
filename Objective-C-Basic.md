## 类与对象

### 类的方法

OC中类的方法只有实例方法和静态方法两种：

```objective-c
@interface Controller : NSObject { NSString *something; }

+ (void)thisIsAStaticMethod; // 静态方法

– (void)thisIsAnInstanceMethod; // 实例方法

@end
```

OC中的方法只要声明在@interface里，就可以认为都是公有的。实际上，OC没有像Java，C++中的那种绝对的私有及保护成员方法，仅仅可以对调用者隐藏某些方法。

声明和实现都写在@implementation里的方法，类的外部是看不到的。

可以使用 Category 来实现私有方法：

```objective-c
// AClass.h
@interface AClass : NSObject

-(void)sayHello;

@end

// AClass.m
@interface AClass(private)

-(void)privateSayHello;

@end

@implementation AClass

-(void)sayHello {
    [self privateSayHello];
}

-(void)privateSayHello {
    NSLog(@"Private Hello");
}
```

使用这种方法时，试图调用`privateSayHello`会引起编译错误。

也可以使用 Extension 来实现私有方法：

```objective-c
// AClass.h 与上面相同

// AClass.m 
@interface AClass()

-(void)privateSayHello;

@end

@implementation AClass

-(void)sayHello {
    [self privateSayHello];
}

-(void)privateSayHello {
    NSLog(@"Private Hello");
}

@end
```

与使用 Category 类似，由于声明隐藏在 .m 中，调用者无法看到其声明，也就无法调用`privateSayHello`这个方法，在ARC下会引发编译错误。

和使用 Category 相比，使用 Extension 有以下两个好处：

1. Extension 声明的方法必须在类的主 @implementation 区间内实现，可以避免使用有名 Category 带来的多个不必要的 implementation 段。
2. 如果 Extension 中声明的方法没有实现，编译器会给出 Warning，使用 Category 则不会。

### 类变量

苹果推荐在OC中使用 @property 来实现成员变量：

```objective-c
@interface AClass : NSObject

@property (nonatomic, copy) NSString *name;

@end
```

使用@property声明的变量可以使用`实例名.变量名`来获取和修改。

@property可以看做是一种语法糖，在 MRC 下，使用 @property 可以看成实现了下面的代码：

```objective-c
// AClass.h
@interface AClass : NSObject{
@public
    NSString *_name;
}

-(NSString*) name;
-(void) setName:(NSString*)newName;
@end

// AClass.m
@implementation AClass

-(NSString*) name{
    return _name;
}

-(void) setName:(NSString *)name{
    if (_name != name) {
        [_name release];
        _name = [name copy];
    }
}
@end
```

也就是说，@property 会自动生成 getter 和 setter， 同时进行自动内存管理。

@property 的说明可以有以下几种：

* readwrite 是可读可写特性；需要生成getter方法和setter方法时
* readonly 是只读特性，只会生成getter方法 不会生成setter方法，不希望属性在类外改变时使用
* assign 是赋值特性，setter方法将传入参数赋值给实例变量；仅设置变量时；
* retain 表示持有特性，setter方法将传入参数先保留，再赋值，传入参数的retaincount会+1;
* copy 表示拷贝特性，setter方法将传入对象复制一份；需要完全一份新的变量时。
* nonatomic 和 atomic ，决定编译器生成的setter getter是否是原子操作。 atomic 表示使用原子操作，可以在一定程度上保证线程安全，一般使用nonatomic，nonatomic编译出的代码更快

默认的 @property 是 readwrite，assign，atomic

### Protocal, Category 和 Extension

OC是单继承的，OC中的类可以实现多个 protocol 来实现类似 C++ 中多重继承的效果。

Protocol

### 参考资料

* [10个Objective-C基础面试题，iOS面试必备](http://www.oschina.net/news/42288/10-objective-c-interview)
* [Objective-C中“私有方法”的实现"](http://blog.sina.com.cn/s/blog_74e9d98d01013au8.html)
* [Objective-C中@property详解](http://www.cnblogs.com/andyque/archive/2011/08/03/2125728.html)