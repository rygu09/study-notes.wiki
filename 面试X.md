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


2017/01—2017/03    基于Android平台的声音信号采集软件的设计
–	开发了一款用于实验室声音信号采集的软件，实现了信号的采集、在线处理和显示。
–	负责FFT频谱模块的设计
–	技术点：1、运用Android的AudioRecord类采集麦克风声音数据；2、通过FFT将时域信号数据转化为频域，信号值转化为dB分贝；3、运用自定义view绘制坐标、频谱数据值；4、通过seekbar滑动监听获取点击位置并显示该频率下的分贝数值