# Android面试题

Android面试题除了Android基础之外，更多的问的是一些源码级别的、原理这些等。所以想去大公司面试，一定要多看看源码和实现方式，常用框架可以试试自己能不能手写实现一下，锻炼一下自己。

[大厂面试题](http://blog.csdn.net/s003603u/article/details/73135803)

### 一、Android基础知识点

* 四大组件是什么

    [Activity\Fragment\Service知识点梳理](https://www.jianshu.com/p/48d7f21a65b6)
    
    [Activity的生命周期，你足够了解吗？](https://www.jianshu.com/p/6d9d830a758d)
    
* 四大组件的生命周期和简单用法
* Activity之间的通信方式
* Activity各种情况下的生命周期
* 横竖屏切换的时候，Activity 各种情况下的生命周期
* Activity与Fragment之间生命周期比较
* Activity上有Dialog的时候按Home键时的生命周期
* 两个Activity 之间跳转时必然会执行的是哪几个方法？

        一般情况下比如说有两个activity,分别叫A,B。
        
        当在A 里面激活B 组件的时候, A会调用onPause()方法,然后B调用onCreate() ,onStart(), onResume()。
        
        这个时候B覆盖了A的窗体, A会调用onStop()方法。
        
        如果B是个透明的窗口,或者是对话框的样式, 就不会调用A的onStop()方法。
        
        如果B已经存在于Activity栈中，B就不会调用onCreate()方法。
* 前台切换到后台，然后再回到前台，Activity生命周期回调方法。弹出Dialog，生命值周期回调方法。
* Activity的四种启动模式对比

        Android任务和返回栈完全解析，细数那些你所不知道的细节
* Activity状态保存于恢复
* fragment各种情况下的生命周期

    [Fragment 的使用，一些你不可不知的注意事项](http://yifeng.studio/2016/12/15/android-fragment-attentions/) 

    [Android Activity和Fragment通信 切换 数据传值](http://blog.csdn.net/whb20081815/article/details/76854099)
* Fragment状态保存startActivityForResult是哪个类的方法，在什么情况下使用？
* 如何实现Fragment的滑动？
* fragment之间传递数据的方式？

    接口回调 EventBus

    [Android、Fragment之间数据传递的三种方式](https://www.jianshu.com/p/f87baad32662)
* Activity 怎么和Service 绑定？
* 怎么在Activity 中启动自己对应的Service？
* service和activity怎么进行数据交互？
* Service的开启方式
* 请描述一下Service 的生命周期
* 谈谈你对ContentProvider的理解
* 说说ContentProvider、ContentResolver、ContentObserver 之间的关系

    [谈谈ContentProvider？](https://zhuanlan.zhihu.com/p/27047228)
* 请描述一下广播BroadcastReceiver的理解
* 广播的分类
* 广播使用的方式和场景
* 在manifest 和代码中如何注册和使用BroadcastReceiver?
* 本地广播和全局广播有什么差别？
* BroadcastReceiver，LocalBroadcastReceiver 区别
* AlertDialog,popupWindow,Activity区别
* Application 和 Activity 的 Context 对象的区别
* Android属性动画特性
* 如何导入外部数据库?

    [Android如何导入外部已存在的数据库文件（附源码）](http://blog.csdn.net/gpwner/article/details/53195925)
* LinearLayout、RelativeLayout、FrameLayout的特性及对比，并介绍使用场景。
* 谈谈对接口与回调的理

        抽象类：具有相同的一类特征的抽象，public/protected（private子类怎么能重写），有抽象方法的一定要声明为抽象类，其中的抽象方法可以为default
        
        接口：弥补抽象类单一继承的缺陷（一个类只能有一个父类），public/public static final
        
        回调：预先写好的处理方法
        
    [面试常客：谈谈你对抽象类和接口的理解](https://juejin.im/entry/59fa7b07518825076a0c4a0c)
* 回调的原理
* 写一个回调demo
* 介绍下SurfView

    [Android中的SurfaceView详解](https://www.jianshu.com/p/b037249e6d31)
* RecycleView的使用
* 序列化的作用，以及Android两种序列化的区别

1、数据持久化 

2、网络传输  

Java对象——>字节流
* 差值器
* 估值器

    [Android属性动画（二）之插值器与估值器](http://blog.csdn.net/qq_24530405/article/details/50630744)
* Android中数据存储方式

### 二、Android源码相关分析

* Android动画框架实现原理

        Android 动画就是通过 ParentView 来不断调整 ChildView 的画布坐标系来实现的

    [动画机制总结](http://blog.csdn.net/m0_37700275/article/details/78690243)
* Android各个版本API的区别

    [android各个版本的新特性](https://www.jianshu.com/p/88409d6f5795)
* Requestlayout，onlayout，onDraw，DrawChild区别与联系
* invalidate和postInvalidate的区别及使用
* Activity-Window-View三者的差别
* 谈谈对Volley的理解
* 如何优化自定义View
* 低版本SDK如何实现高版本api？
* 描述一次网络请求的流程
* HttpUrlConnection 和 okhttp关系
* Bitmap对象的理解
* looper架构
* ActivityThread，AMS，WMS的工作原理
* 自定义View如何考虑机型适配
* 自定义View的事件
* AstncTask+HttpClient 与 AsyncHttpClient有什么区别？
* LaunchMode应用场景
* AsyncTask 如何使用?
* SpareArray原理
* 请介绍下ContentProvider 是如何实现数据共享的？
* AndroidService与Activity之间通信的几种方式
* IntentService原理及作用是什么？
* 说说Activity、Intent、Service 是什么关系
* ApplicationContext和ActivityContext的区别
* SP是进程同步的吗?有什么方法做到同步？
* 谈谈多线程在Android中的使用
* 进程和 Application 的生命周期
* 封装View的时候怎么知道view的大小
* RecycleView原理
* AndroidManifest的作用与理解

### 三、常见的一些原理性问题

* Handler机制和底层实现
* Handler、Thread和HandlerThread的差别
* handler发消息给子线程，looper怎么启动？
* 关于Handler，在任何地方new Handler 都是什么线程下?
* ThreadLocal原理，实现及如何保证Local属性？
* 请解释下在单线程模型中Message、Handler、Message Queue、Looper之间的关系
* 请描述一下View事件传递分发机制
* Touch事件传递流程
* 事件分发中的onTouch 和onTouchEvent 有什么区别，又该如何使用？
* View和ViewGroup分别有哪些事件分发相关的回调方法
* View刷新机制

    [Android View刷新机制](http://blog.csdn.net/chenzhiqin20/article/details/8628952)
* View绘制流程
* 自定义控件原理
* 自定义View如何提供获取View属性的接口？
* Android代码中实现WAP方式联网
* AsyncTask机制
* AsyncTask原理及不足
* 如何取消AsyncTask？
* 为什么不能在子线程更新UI？
* ANR产生的原因是什么？
* ANR定位和修正
* oom是什么？
* 什么情况导致oom？
* 有什么解决方法可以避免OOM？
* Oom 是否可以try catch？为什么？
* 内存泄漏是什么？
* 什么情况导致内存泄漏？
* 如何防止线程的内存泄漏？
* 内存泄露场的解决方法
* 内存泄漏和内存溢出区别？
* LruCache默认缓存大小

    [开发中常见的缓存算法–Lru算法](http://ethanhua.cn/archives/181)
* ContentProvider的权限管理(解答：读写分离，权限控制-精确到表级，URL控制)
* 如何通过广播拦截和abort一条短信？
* 广播是否可以请求网络？
* 广播引起anr的时间限制是多少？
* 计算一个view的嵌套层级
* Activity栈
* Android线程有没有上限？
* 线程池有没有上限？
* ListView重用的是什么？
* Android为什么引入Parcelable？
* 有没有尝试简化Parcelable的使用？

### 四、开发中常见的一些问题

* ListView 中图片错位的问题是如何产生的?
* ListView图片加载错乱的原理和解决方案

    [ Android ListView异步加载图片乱序问题，原因分析及解决方案](http://blog.csdn.net/guolin_blog/article/details/45586553)
* 混合开发有了解吗？

    [谈谈App混合开发](https://bxbxbai.github.io/2015/08/16/talk-about-bybird-app/)
    
    [H5是什么](https://www.zhihu.com/question/30363342)
* 知道哪些混合开发的方式？说出它们的优缺点和各自使用场景？（解答：比如:RN，weex，H5，小程序，WPA等。做Android的了解一些前端js等还是很有好处的)；
* 屏幕适配的处理技巧都有哪些?

        图片 dp
        
        布局 layout-w480dp / value文件夹、value-w480dp文件夹 不同的dimens / weight权重

* 服务器只提供数据接收接口，在多线程或多进程条件下，如何保证数据的有序到达？
* 动态布局的理解

    [【腾讯Bugly干货分享】Android动态布局入门及NinePatchChunk解密](http://www.cnblogs.com/bugly/p/5833580.html)

* 怎么去除重复代码？

    [如何有效的减少重复的代码](http://toughcoder.net/blog/2014/10/25/tricks-to-remove-duplicates/)
* 画出 Android 的大体架构图
* Recycleview和ListView的区别
* 动态权限适配方案，权限组的概念

    [Android6.0动态权限申请步骤以及需要注意的一些坑](https://www.jianshu.com/p/a51593817825)
* Android系统为什么会设计ContentProvider？
* 下拉状态栏是不是影响activity的生命周期
* 如果在onStop的时候做了网络请求，onResume的时候怎么恢复？
* Bitmap 使用时候注意什么？
* Bitmap的recycler()
* Android中开启摄像头的主要步骤
* ViewPager使用细节，如何设置成每次只初始化当前的Fragment，其他的不初始化？
* 点击事件被拦截，但是想传到下面的View，如何操作？
* 微信主页面的实现方式
* 微信上消息小红点的原理
* CAS介绍（这是阿里巴巴的面试题，我不是很了解，可以参考博客: [CAS简介](http://blog.csdn.net/jly4758/article/details/46673835)）
