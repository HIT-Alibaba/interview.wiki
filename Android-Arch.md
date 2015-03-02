总的来说，Android的系统体系结构分为**四层**，自顶向下分别是：
+ 应用程序(Applications)
+ 应用程序框架(Application Frameworks)
+ 系统运行库与Android运行环境(Libraris & Android Runtime)
+ Linux内核(Linux Kernel)

*安卓系统结构示意图*<br/>
![Android System Architecture](/img/android-system-architecture.jpg)

下面对每层进行详细说明

###1. 应用程序(Applications)

Android会同一系列核心应用程序包一起发布，该应用程序包包括email客户端，SMS短消息程序，日历，地图，浏览器，联系人管理程序等。所有的应用程序都是使用JAVA语言编写的。通常开发人员就处在这一层。

###2. 应用程序框架(Application Frameworks)

提供应用程序开发的各种API进行快速开发，也即隐藏在每个应用后面的是一系列的服务和系统，大部分使用Java编写，所谓官方源码很多也就是看这里，其中包括：

+ 丰富而又可扩展的视图（Views），可以用来构建应用程序， 它包括列表（lists），网格（grids），文本框（text boxes），按钮（buttons）， 甚至可嵌入的web浏览器。
+ 内容提供器（Content Providers）使得应用程序可以访问另一个应用程序的数据（如联系人数据库）， 或者共享它们自己的数据
+ 资源管理器（Resource Manager）提供 非代码资源的访问，如本地字符串，图形，和布局文件（ layout files ）。
+ 通知管理器 （Notification Manager） 使得应用程序可以在状态栏中显示自定义的提示信息。
+ 活动管理器（ Activity Manager） 用来管理应用程序生命周期并提供常用的导航回退功能。

###3. 系统运行库与Android运行环境(Libraris & Android Runtime)

Android 包含一些C/C++库，这些库能被Android系统中不同的组件使用。它们通过 Android 应用程序框架为开发者提供服务。以下是一些核心库：
* **Bionic系统 C 库** - 一个从 BSD 继承来的标准 C 系统函数库（ libc ）， 它是专门为基于 embedded linux 的设备定制的。
* **媒体库** - 基于 PacketVideo OpenCORE；该库支持多种常用的音频、视频格式回放和录制，同时支持静态图像文件。编码格式包括MPEG4, H.264, MP3, AAC, AMR, JPG, PNG 。
* **Surface Manager** - 对显示子系统的管理，并且为多个应用程序提 供了2D和3D图层的无缝融合。这部分代码
* **Webkit,LibWebCore** - 一个最新的web浏览器引擎用，支持Android浏览器和一个可嵌入的web视图。鼎鼎大名的 Apple Safari背后的引擎就是Webkit
* **SGL** - 底层的2D图形引擎
* **3D libraries** - 基于OpenGL ES 1.0 APIs实现；该库可以使用硬件 3D加速（如果可用）或者使用高度优化的3D软加速。
* **FreeType** -位图（bitmap）和矢量（vector）字体显示。
* **SQLite** - 一个对于所有应用程序可用，功能强劲的轻型关系型数据库引擎。

