## android中的线程和线程池

### 1、Handler

Looper构造方法，创建了一个MessageQueue（消息队列）

```
private Looper(boolean quitAllowed) {  
        mQueue = new MessageQueue(quitAllowed);  
        mRun = true;  
        mThread = Thread.currentThread();  
}  
```
Looper.prepare()方法,将Looper线程和当前线程（ThreadLocal）绑定

```
public static final void prepare() {  
        if (sThreadLocal.get() != null) {  
            throw new RuntimeException("Only one Looper may be created per thread");  
        }  
        sThreadLocal.set(new Looper(true));  
} 
```
Looper.loop()方法中


```
Message msg = queue.next() //取出message

msg.target.dispatchMessage(msg); //调用，将message分发给Handler
```
Handler 的 dispatchMessage(msg) 方法
```
public void dispatchMessage(Message msg) {  
        if (msg.callback != null) {  
            handleCallback(msg);  //msg.callback是Runnable对象，就是post方法传递的Runnable参数
        } else {  
            if (mCallback != null) {  
                if (mCallback.handleMessage(msg)) {  
                    return;  
                }  
            }  
            handleMessage(msg);  
        }  
    }  
```


### 2、AsyncTask
- 轻量级异步类，抽象的泛型类
- 封装了Handler和线程池
- 有两个线程池，SerialExecutor和THREAD_POOL_EXECUTOR，一个用于任务排队，一个真正执行任务
- InternalHandler用于将执行线程切换到主线程

注意scheduleNext()方法：
```
private static class SerialExecutor implements Executor {  
    final ArrayDeque<Runnable> mTasks = new ArrayDeque<Runnable>();  
    Runnable mActive;  
  
    public synchronized void execute(final Runnable r) {  
        mTasks.offer(new Runnable() {  
            public void run() {  
                try {  
                    r.run();  
                } finally {  
                    scheduleNext();  
                }  
            }  
        });  
        if (mActive == null) {  
            scheduleNext();  
        }  
    }  
  
    protected synchronized void scheduleNext() {  
        if ((mActive = mTasks.poll()) != null) {  
            THREAD_POOL_EXECUTOR.execute(mActive);  
        }  
    }  
}  
```

### 3、HandlerThread
- HandlerThread 是一个包含 Looper 的 Thread，我们可以直接使用这个 Looper 创建 Handler。

- 使用场景：在子线程中执行耗时的、可能有多个任务的操作

[链接：HandlerThread 使用场景的例子和源码解析](http://blog.csdn.net/u011240877/article/details/72905631)

run() 方法
```
public void run() {
        mTid = Process.myTid();
        Looper.prepare();            //帮我们创建了 Looepr
        synchronized (this) {
            mLooper = Looper.myLooper();
            notifyAll();    //Looper 已经创建，唤醒阻塞在获取 Looper 的线程
        }
        Process.setThreadPriority(mPriority);
        onLooperPrepared();    
        Looper.loop();        //开始循环
        mTid = -1;
    }
```

我们要在子类中重写 onLooperPrepared，做一些初始化工作，比如一个实际的例子

```
protected void onLooperPrepared() {    //执行初始化任务
        super.onLooperPrepared();
        mWorkerHandler = new Handler(getLooper(), this);    //使用子线程中的 Looper
        if (mUIHandler == null) {
            throw new IllegalArgumentException("Not set UIHandler!");
        }

        //将接收到的任务消息挨个添加到消息队列中
        for (String url : mDownloadUrlList) {
            Message message = mWorkerHandler.obtainMessage();
            Bundle bundle = new Bundle();
            bundle.putString(KEY_URL, url);
            message.setData(bundle);
            mWorkerHandler.sendMessage(message);
        }
    }
```

### 4、IntentService

- 特殊的servcice，继承service，是个抽象类

- 封装了HandlerThread 和 Handler

- 要重写onHandleIntent

#### 启动 IntentService 为什么不需要新建线程？

[参考链接](https://www.jianshu.com/p/332b6daf91f0)
```
// IntentService 源码中的 onCreate() 方法
@Override
public void onCreate() {
    super.onCreate();
    // HandlerThread 继承自 Thread，内部封装了 Looper，在这里新建线程并启动，所以启动 IntentService 不需要新建线程。
    HandlerThread thread = new HandlerThread("IntentService[" + mName + "]");
    thread.start();

    // 获得工作线程的 Looper，并维护自己的工作队列。
    mServiceLooper = thread.getLooper();
    // mServiceHandler 是属于工作线程的。
    mServiceHandler = new ServiceHandler(mServiceLooper);
}

private volatile ServiceHandler mServiceHandler;

private final class ServiceHandler extends Handler {
    public ServiceHandler(Looper looper) {
        super(looper);
    }

    @Override
    public void handleMessage(Message msg) {
        // onHandleIntent 方法在工作线程中执行，执行完调用 stopSelf() 结束服务。
        onHandleIntent((Intent)msg.obj);
        stopSelf(msg.arg1);
    }
}

@WorkerThread
protected abstract void onHandleIntent(Intent intent);
```


