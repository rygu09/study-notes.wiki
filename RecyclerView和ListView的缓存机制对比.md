[RecyclerView和ListView的缓存机制对比！！！
](https://www.jianshu.com/p/ff201019355a)

#### 缓存不同

RecyclerView中的CacheViews(屏幕外)获取缓存时,是通过匹配item的pos获取目标位置的缓存,这样做的好处是,当数据元不变的时候,无需重新bindview.而同样是离屏的缓存,在ListView从mScrapViews根据pos获取相应的缓存,但并没有直接使用,而是重新getView,这样就会导致重新bindView。

ListView中通过pos获取的是view,即pos->view;而RecyclerView中通过pos获取的是ViewHolder,即pos->(view,ViewHolder,flag);
从流程上可以看出,标志flag的作用是判断view是否需要重新bindView,这也是RecyclerView实现局部刷新的一个核心.

#### 局部刷新

ListView和RecyclerView最大的区别在于数据源改变时的缓存的处理逻辑，ListView是"一锅端"，将所有的mActiveViews都移入了二级缓存mScrapViews.
　　而RecyclerView则是更加灵活地对每个View修改标志位，区分是否重新bindview.


|----|是否需要回调createView|是否需要回调bindVIew|声明周期|备注|
|:---:|:----:|:----:|:----:|:----:|
|mActiveViews|否|否|onLayout函数周期内|用于屏幕内itemView快速重用|
|mScrapViews|否|是|当mAdapter一致,当mAdapter被更换时,mScrapViews被清空|

|----|是否需要回调createView|是否需要回调bindVIew|声明周期|备注|
|:---:|:----:|:----:|:----:|:----:|
|mAttachedScrap|否|否|onLayout函数周期内|用于屏幕内itemView快速重用|
|mScrapViews|否|是|当mAdapter一致,当mAdapter被更换时,mScrapViews被清空|默认上限为2,即缓存屏幕外2个ItemView|
|mViewCacheExtension||||不直接使用,需要用户在定制,默认不实现|
|mRecyclerPool|否|是|与自身生命周期一致,不再被引用时即被释放|默认上限为5,技术上可以实现所有的RecyclerViewPool共用同一个|