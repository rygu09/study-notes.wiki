### 要求！！！！！！！！
熟悉Java程序设计和Android应用层开发
熟练使用 Android Studio、Eclipse开发工具
1. 熟悉Java内存模型和垃圾回收机制
2. git版本控制
2. Android四大组件、fragment和常用控件
3. 异步消息处理
4. view绘制流程和自定义view绘制，事件分发机制
4. SQLite
5. 性能优化（布局优化、bitmap优化、内存优化）
6. 了解基本数据结构和算法
7. 设计模式
8. 动画机制
9. Binder机制
10. Http，TCP/IP，socket
11. html+css
12. MVC/MVP系统架构
13. 使用过的开源库：gson，OkHttp，Glide

[okhttp,retrofit,android-async-http,volley应该选择哪一个](https://www.jianshu.com/p/2fa728c8b366)

#### recyclerview和listview的区别
1、viewholder是否必须
2、Layoutmanager
3、recyclerview方便的实现一些动画
4、item的监听

Debug通常称为调试版本，不能上架，debug.keystore在不同的机器上所生成的可能都不一样，软件不具备升级功能

Release通常称为发布版本

## 还没有看的知识点：
- glide
- [contentprovider](https://www.jianshu.com/p/f5ec75a9cfea)
- 各种网络请求框架的对比
- DiskLruCache怎样在sd卡中实现Lru缓存
- [防止SQL注入](https://github.com/astaxie/build-web-application-with-golang/blob/master/zh/09.4.md)

#### 新闻客户端

- 实现新闻、图片等内容的网络获取和界面展示，下拉刷新等功能；
- MVP架构；
- Tablayout + Viewpager实现模块间切换；
- SwipeRefreshLayout + RecyclerView + cardview 实现新闻列表展示和下拉刷新
- OkHttp + Gson + Glide实现网络数据获取和解析

SwipeBackLayout
```
mSwipeBackLayout = getSwipeBackLayout();
        mSwipeBackLayout.setEdgeSize(ToolUtils.getWidthInPx(this));
        mSwipeBackLayout.setEdgeTrackingEnabled(SwipeBackLayout.EDGE_LEFT);
```
htmltextview
```
<org.sufficientlysecure.htmltextview.HtmlTextView
                android:id="@+id/htNewsContent"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:padding="12dp"
                android:textAppearance="@android:style/TextAppearance.Small" />
```

#### 0、MVP架构

View层视图层，包含界面相关功能，例如各种Activity，Fragment，View，Adapter等。持有presenter层的引用 Fragment

Presenter层：逻辑控制层 负责view和model的控制交互 接收view层的网络数据加载请求，分发给对应的model层处理、同时监听Model层的处理结果，将结果反馈给view层

Model层：封装各种数据来源

#### 1、Tablayout + Viewpager实现模块间切换；

Viewpager在使用Fragment作为子视图时

detach：

对应执行的是Fragment生命周期中onPause()->onDestroyView()的方法，此时并没有执行onDestroy和onDetach方法。所以在恢复时只需要attach方法即可（可以在FragmentPagerAdapter的instantiateItem方法中看到调用，对应源码下面给出），attach方法对应的是执行Fragment生命周期中onCreateView()->onResume()。

remove：

比起detach，remove的做法很直接，它直接对应执行了Fragment生命周期中onPause()-onDetach()的方法，所以在恢复(这里需要重新add了)时，需要执行的是add方法（可以在FragmentPagerStateAdapter的instantiateItem方法中看到调用，对应源码下面给出），add方法对应执行了Fragment生命周期中onAttach()-onResume()的方法。

![image](https://github.com/rygu09/image_cache/blob/master/3104089-957de696ccdcdbab.png)

而三种Adapter的缓存策略则各有不同：

- PagerAdapter：缓存三个，通过重写instantiateItem和destroyItem达到创建和销毁view的目的。
- FragmentPagerAdapter：内部通过FragmentManager来持久化每一个Fragment，在destroyItem方法调用时只是detach对应的Fragment，并没有真正移除！
- FragmentPagerStateAdapter：内部通过FragmentManager来管理每一个Fragment，在destroyItem方法 调用时移除对应的Fragment。

所以，我们分情况使用这三个Adapter

- PagerAdapter：当所要展示的视图比较简单时适用
- FragmentPagerAdapter：当所要展示的视图是Fragment，并且数量比较少时适用
- FragmentStatePagerAdapter：当所要展示的视图是Fragment，并且数量比较多时适用

写一个MyPagerAdapter extends FragmentPagerAdapter

在addFragment将fragment实例添加进 private List<Fragment> mFragments

当然每个Fragment中提供newInstance方法

myPagerAdapter.addFragment(NewsFragment.newInstance(NEWS_TYPE_TOP),getString(R.string.news));

mTablayout.setupWithViewPager(mViewPager);

#### 2、OkHttp + Gson + Glide实现网络数据获取和解析

因为会多次用到，封装了okhttp，对外提供get、post等方法

[get、post区别](https://zhuanlan.zhihu.com/p/22536382)

```
final Request request = new Request.Builder().url(url).build();

mOkHttpClient.newCall(request).enqueue(new Callback()中的onResponse
```


```
/**
     * get请求
     * @param url  请求url
     * @param callback  请求回调
     */
    public static void get(String url, ResultCallback callback) {
        getmInstance().getRequest(url, callback);
    }
```

定义了抽象的请求回调类ResultCallback
```
public static abstract class ResultCallback<T> {
        
        /**
         * 请求成功回调
         * @param response
         */
        public abstract void onSuccess(T response);

        /**
         * 请求失败回调
         * @param e
         */
        public abstract void onFailure(Exception e);
    }
```
在onSuccess中返回一个response，json包

```
 public void onSuccess(String response) {
                NewsDetailBean newsDetailBean = NewsJsonUtils.readJsonNewsDetailBeans(response, docid);
                listener.onSuccess(newsDetailBean);
            }
```
GSON解析这个response
```
public static NewsDetailBean readJsonNewsDetailBeans(String res, String docId) {
        NewsDetailBean newsDetailBean = null;
        try {
            JsonParser parser = new JsonParser();
            JsonObject jsonObj = parser.parse(res).getAsJsonObject();
            JsonElement jsonElement = jsonObj.get(docId);
            if(jsonElement == null) {
                return null;
            }
            newsDetailBean = JsonUtils.deserialize(jsonElement.getAsJsonObject(), NewsDetailBean.class);
        } catch (Exception e) {
            LogUtils.e(TAG, "readJsonNewsBeans error" , e);
        }
        return newsDetailBean;
    }
```

```
/**
     * 将json对象转换为实体对象
     * @param json
     * @param clz
     * @param <T>
     * @return
     * @throws JsonSyntaxException
     */
    public static <T> T deserialize(JsonObject json, Class<T> clz) throws JsonSyntaxException {
        return mGson.fromJson(json, clz);
    }
```
Fragment中用RecyclerView展示新闻列表
NewsAdapter extends RecyclerView.Adapter<RecyclerView.ViewHolder>

**定义内部类继承自ViewHolder，视图复用**

在onCreateViewHolder中inflate布局

在onBindViewHolder中将视图和数据（新闻实体类）绑定

新闻列表中图片的加载是在onBindViewHolder中，因为要在这个方法中setimageView

```
ImageLoaderUtils.display(mContext, ((ItemViewHolder) holder).mNewsImg, news.getImgsrc());

Glide.with(context).load(url).placeholder(R.drawable.ic_image_loading)
                .error(R.drawable.ic_image_loadfail).crossFade().into(imageView);
```

为RecyclerView的每个子item设置setOnClickListener，然后在onClick中再调用一次对外封装的接口，将这个事件传递给外面的调用者。而“为RecyclerView的每个子item设置setOnClickListener”在Adapter中设置。


```
public interface OnItemClickListener {
        public void onItemClick(View view, int position);
    }
```
在newsFragment中调用以下方法

```
private NewsAdapter.OnItemClickListener mOnItemClickListener = new NewsAdapter.OnItemClickListener() {
        @Override
        public void onItemClick(View view, int position) {
            if (mData.size() <= 0) {
                return;
            }
            NewsBean news = mAdapter.getItem(position);
            Intent intent = new Intent(getActivity(), NewsDetailActivity.class);
            intent.putExtra("news", news);

            View transitionView = view.findViewById(R.id.ivNews);

            //Activity 转场动画用
            ActivityOptionsCompat options =
                    ActivityOptionsCompat.makeSceneTransitionAnimation(getActivity(),
                            transitionView, getString(R.string.transition_news_img));

            ActivityCompat.startActivity(getActivity(), intent, options.toBundle());
        }
    };
```
#### 详细新闻列表

CollapsingToolbarLayout

NestedScrollView

mNewsDetailView.showNewsDetialContent(newsDetailBean.getBody())

#### 下拉刷新

SwipeRefreshLayout在V4包下，作为一个布局，可以在内部嵌套如listview，recycleView

SwipeRefreshLayout.OnRefreshListener的onRefresh()中

```
swipeRefreshLayout.setRefreshing(false);
newAdapter.notifyDataSetChanged();
```

#### 上拉加载
```
private RecyclerView.OnScrollListener mOnScrollListener = new RecyclerView.OnScrollListener() {

        private int lastVisibleItem;

        @Override
        public void onScrolled(RecyclerView recyclerView, int dx, int dy) {
            super.onScrolled(recyclerView, dx, dy);
            lastVisibleItem = mLayoutManager.findLastVisibleItemPosition();
        }

        @Override
        public void onScrollStateChanged(RecyclerView recyclerView, int newState) {
            super.onScrollStateChanged(recyclerView, newState);
            if (newState == RecyclerView.SCROLL_STATE_IDLE
                    && lastVisibleItem + 1 == mAdapter.getItemCount()
                    && mAdapter.isShowFooter()) {
                //加载更多
                LogUtils.d(TAG, "loading more data");
                mNewsPresenter.loadNews(mType, pageIndex + Urls.PAZE_SIZE);
            }
        }
    };
```


[footer详解](https://juejin.im/post/58ef5588ac502e006c169a08)

## FFTchart

1、运用Android的AudioRecord类采集麦克风声音数据

2、通过FFT将时域信号数据转化为频域，信号值转化为dB分贝

3、运用自定义view绘制坐标、频谱数据值

4、通过seekbar滑动监听获取点击位置并显示该频率下的分贝数值、

采样率44100Hz，采样点数4096

那奎斯特采样定理：采样频率大于2倍的最高频率

通过AudioRecord类获得麦克风采集的声音数据，pcm数据流，存入一个4096大小的数组，利用fft将时域信号数据转化为频域


```
while (thread != null) {
                // Read a buffer of data
                /**
                 * 每次读1024个点
                 */
                size = audioRecord.read(data, 0, STEP);

                // Stop the thread if no data or error state
                if (size <= 0) {
                    thread = null;
                    break;
                }
```

```
//-90.3=20log(1/32768)
  level_dB_fft[i] =10.0* Math.log10(( xa[i] /32768) *( xa[i] /32768))+90.3;
```
SeekBar.OnSeekBarChangeListener
```
public void onProgressChanged(SeekBar seekBar, int i, boolean b) {
          spectrum.index=i;
    }
```

拿到当前的触点位置

FFT的基本思想是把原始的N点序列，依次分解成一系列的短序列。充分利用DFT计算式中指数因子 所具有的对称性质和周期性质，进而求出这些短序列相应的DFT并进行适当组合，达到删除重复计算，减少乘法运算和简化结构的目的。

new了一个Audio线程继承自Runnable，在线程中提供start，run，stop供主线程的Activity调用
```
protected void start() {
            // Start the thread
            thread = new Thread(this, "Audio");
            thread.start();
        }

public void run() {
            processAudio();
        }

protected void stop() {
            // Stop and release the audio recorder
            cleanUpAudioRecord();

            Thread t = thread;
            thread = null;

            // Wait for the thread to exit
            while (t != null && t.isAlive())
                Thread.yield();
        }
        
private void cleanUpAudioRecord() {
            if (audioRecord != null &&
                    audioRecord.getState() == AudioRecord.STATE_INITIALIZED) {

                if (audioRecord.getRecordingState() ==
                        AudioRecord.RECORDSTATE_RECORDING)
                    audioRecord.stop();

                audioRecord.release();
            }
        }

```

run方法中的processAudio
```
 protected void processAudio() {
            // Assume the output sample will work on the input as
            // there isn't an AudioRecord.getNativeInputSampleRate()
            /*****  44100  *******/
            sample =
                    AudioTrack.getNativeOutputSampleRate(AudioManager.STREAM_MUSIC);

            // Get buffer size
            int size =
                    AudioRecord.getMinBufferSize(sample,
                            AudioFormat.CHANNEL_IN_MONO,
                            AudioFormat.ENCODING_PCM_16BIT);

            // Create the AudioRecord object
            audioRecord =
                    new AudioRecord(input, sample,
                            AudioFormat.CHANNEL_IN_MONO,
                            AudioFormat.ENCODING_PCM_16BIT,
                            size);

            // Calculate fps
            fps = (double) sample / SAMPLES;/*********  44100/4096 **********/

            // Start recording
            audioRecord.startRecording();

            // Continue until the thread is stopped
            while (thread != null) {
                // Read a buffer of data
                /**
                 * 每次读1024个点
                 */
                size = audioRecord.read(data, 0, STEP);

                // Stop the thread if no data or error state
                if (size <= 0) {
                    thread = null;
                    break;
                }
/**
 * 应该是为了更新数据,每次将buffer[]中的后SAMPLE-STEP移到开始,data[i]给后STEP个数据
 */
                // Move the main data buffer up
                //将buffer中的从STEP开始的SAMPLES - STEP长度的数据拷贝
                //拷贝位置是buffer中的0位开始
                System.arraycopy(buffer, STEP, buffer, 0, SAMPLES - STEP);

                //再将data[i]赋值给buffer中的SAMPLES - STEP以后的数据，长度为STEP
                for (int i = 0; i < STEP; i++)
                    buffer[(SAMPLES - STEP) + i] = data[i];

                for (int i = 0; i < SAMPLES; i++)
                    xr[i] = buffer[i];

                //构造要fft的数组
                Complex[] data_need_process=new Complex[4096];
                for (int i = 0; i < data_need_process.length; i++) {
                    data_need_process[i] = new Complex(xr[i], xi[i]);
                }

                //进行fft
                //得到实部+虚部的数组
                Complex[] Y = fft(data_need_process);

                // Process FFT output
                //将数组换算成dB
                for (int i = 0; i < RANGE; i++) {
                    xa[i] = Y[i].abs(); //取模
                    xa[i] = xa[i]/(SAMPLES/2);//换算成实际幅值
                    if(xa[i]<1)
                        xa[i]=1;

                    //-90.3=20log(1/32768)
                    level_dB_fft[i] =10.0* Math.log10(( xa[i] /32768) *( xa[i] /32768))+90.3;

                    if(level_dB_fft[i]<0)
                        level_dB_fft[i]=0;
                }

                // Do a full process run every N
                //每N个点计算一次
                if (++counter % N != 0)
                    continue;

/**重绘  Update spectrum
 * postInvalidate(); 与invalidate()方法区别就是，postInvalidate()方法可以在UI线程执行，也可以在工作线程执行
   而invalidate()只能在UI线程操作。但是从重绘速率讲：invalidate()效率高。
  */
                spectrum.postInvalidate();

                // Update frequency and dB every M
                //每M个点重绘一次
                if (counter % M != 0)
                    continue;

                // Level
                double level = 0.0;
/**
 * 计算4096个点的平均dB值
 */
                //16bit采样 2的16次方/2=32768
                for (int i = 0; i < SAMPLES; i++)
                    level += ( buffer[i] / 32768.0) *
                            ( buffer[i] / 32768.0);

                level = level / SAMPLES;

                double dB = Math.log10(level) * 10.0 + 90.3;
/**
 * 计算1024个点的平均dB值
 */
                double level2=0;
                for (int i = 0; i < STEP; i++){

                    level2 += ((double) data[i] / 32768.0) *
                            ((double) data[i] / 32768.0);
                }
                level2 = level2 / STEP;
                double dB2 = Math.log10(level2) * 10.0 + 90.3;

                final String s1 = String.format(Locale.getDefault(),
                            "%1.1fdB", dB);
                final String s2 = String.format(Locale.getDefault(),
                            "%1.1fdB", dB2);
                tv_dB_1.post(new Runnable() {
                    @Override
                    public void run() {
                        tv_dB_1.setText("每4096个点取均值"+"  "+s1);
                        tv_dB_2.setText("每1024个点取均值"+"  "+s2);
                    }
                });

            }

            // Stop and release the audio recorder
            cleanUpAudioRecord();
        }
```

spectrum
```
public class Spectrum extends View {
    private int width;
    private int height;

    private Path path;
    private Path fillPath;
    private Paint paint;

    private Bitmap graticule;

    private float max;

    protected MainActivity.Audio audio;

    protected float index;

    // Spectrum
    public Spectrum(Context context, AttributeSet attrs) {
        super(context, attrs);

        // Create paths and paint
        path = new Path();
        fillPath = new Path();
        paint = new Paint();
    }

    // On size changed
    @Override
    protected void onSizeChanged(int w, int h, int oldw, int oldh) {
        super.onSizeChanged(w, h, oldw, oldh);

        // Get dimensions
        width = w;
        height = h;
    }

    // On draw
    @Override
    protected void onDraw(Canvas canvas) {
        // Check for data
        if ((audio == null) || (audio.level_dB_fft == null)) {
            canvas.drawColor(Color.BLACK);
            return;
        }

        // Calculate x scale
        float xscale = (float) Math.log(audio.level_dB_fft.length) / width;
        // Calculate the scaling
        //canvas y坐标的最大值 大概取了下100
        float yscale = (height / 100);

        // Create graticule
        if (graticule == null || graticule.getWidth() != width ||
                graticule.getHeight() != height) {
            // Create a bitmap for the graticule
            graticule = Bitmap.createBitmap(width, height,
                    Bitmap.Config.ARGB_8888);
            Canvas c = new Canvas(graticule);

            // Black background
            c.drawColor(Color.WHITE);

            // Set up paint
            paint.setStrokeWidth(2);
            paint.setAntiAlias(true);
            paint.setStyle(Paint.Style.STROKE);
            paint.setColor(Color.argb(30,0,0,0));

            //画背景竖线
            float fa[] = {1};
            float ma[] = {1, 10, 100, 1000, 10000};
            for (float m : ma) {
                for (float f : fa) {
                    /**
                     * x其实是 第几个点对应的 手机屏幕中的位置
                     * 如Fn=(n-1)*Fs/N, Fn是实际频率点，
                     * x=width* log(Fn/ (44100/4096) )/ log2048
                     */
                    float x = (float) Math.log((f * m) / audio.fps) / xscale;
                    c.drawLine(x, 0, x, height, paint);
                }
            }

            //画背景横线
            for (int i = 0; i < height; i += MainActivity.SIZE * 5) {
                c.drawLine(0, i, width, i, paint);
            }
        }
        canvas.translate(0, height);
        canvas.scale(1, -1);

        // Draw the graticule
        canvas.drawBitmap(graticule, 0, 0, null);

//        // Rewind path
//        // path.rewind():清除掉path里的线条和曲线，但是会保留内部的数据结构以便重用；
//        path.rewind();
//        path.moveTo(0, 0);
/**
 * ------------------      画数据       ---------------------------
 */
        double[] fn=new double[2048];
        double[] x_fn=new double[2048];
        paint.setColor(Color.RED);
        paint.setStrokeWidth(3.5f);
//        paint.setStyle(Paint.Style.FILL);
        for(int i=0;i<2048;i++){
            fn[i]=(i-1)*44100/4096;
            x_fn[i]=Math.log(fn[i] / audio.fps) / xscale;
            canvas.drawLine((float) x_fn[i], 0, (float) x_fn[i], (float) audio.level_dB_fft[i]*yscale, paint);
        }

        // Draw index
        //就是seekbar滑动时在频谱canvas中滑动的竖线
        if (index > 0 && index < width) {
            // Blue index
            paint.setColor(Color.argb(200,0,0,255));
            paint.setStrokeWidth(1.8f);
            float gap=6f;
            canvas.drawLine(index-gap, 0, index-gap, height-10, paint);
            canvas.drawLine(index+gap, 0, index+gap, height-10, paint);
            canvas.drawLine(index-gap, height-10, index+gap, height-10, paint);

//             Draw frequency value
            canvas.scale(1, -1);
            /**
             * x=log(s/fps)/scale,反求s即是string s,s为频率
             */
            float frequency=(float) Math.pow(Math.E, index * xscale) * 44100 / 4096;
            String s = String.format(Locale.getDefault(), "%1.1fHz",
                    frequency);
            paint.setStrokeWidth(2);
            paint.setColor(Color.BLACK);
            paint.setStyle(Paint.Style.FILL_AND_STROKE);
            paint.setTextSize(height /16);
            paint.setTextAlign(Paint.Align.CENTER);
            canvas.drawText(s, index, -height / 2, paint);

            int n=Math.round(frequency/(44100/4096)+1);

            String s_value = String.format(Locale.getDefault(), "%1.1fdB",
                    (float) audio.level_dB_fft[n]);
            canvas.drawText(s_value, index, -height / 2 - height / 12, paint);

        }
```
