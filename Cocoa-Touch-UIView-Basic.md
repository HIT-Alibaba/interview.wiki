UIView 表示屏幕上的一块矩形区域，负责渲染区域的内容，并且响应该区域内发生的触摸事件。它在iOS App中占有绝对重要的地位，因为iOS中几乎所有可视化控件都是 UIView 的子类。

UIView 可以负责以下几种任务：

* 绘制和动画
* 布局和视图管理
* 事件处理

## 绘制和动画

### 视图绘制

UIView 是按需绘制的，当整个视图或者视图的一部分由于布局变化，变成可见的，系统会要求视图进行绘制。对于那些需要使用 UIKit 或者 CoreGraphics 进行自定义绘制的视图，系统会调用`drawRect:`方法进行绘制。

当视图内容发生变化时，需要调用`setNeedsDisplay`或者`setNeedsDisplayInRect:`方法，告诉系统该重新绘制这个视图了。调用这个方法之后，系统会在下一个绘制周期更新这个视图的内容。由于系统要等到下一个绘制周期才真正进行绘制，可以一次性对多个视图调用`setNeedsDisplay`，它们会同时被更新。



### 参考资料

* [UIView详解](http://blog.csdn.net/chengyingzhilian/article/details/7894276)