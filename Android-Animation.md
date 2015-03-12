##Android中的动画
###综述
Android中的动画分为补间动画(Tweened Animation)和逐帧动画(Frame-by-Frame Animation)。没有意外的，补间动画是在几个关键的节点对对象进行描述又系统进行填充。而逐帧动画是在固定的时间点以一定速率播放一系列的drawable资源。下面对两种动画进行分别简要说明。

###补间动画
补间动画分为如下种

+ Alpha 淡入淡出
+ Scale 缩放
+ Rotate 旋转
+ Translate 平移

这些动画是可以同时进行和顺次进行的。需要用到AnimationSet来实现。调用AnimationSet.addAnimation()即可。
实现方法举例:
'''
(Button)btn_a = (Button)findViewById(...);
'''