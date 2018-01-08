[RecyclerView和ListView的缓存机制对比！！！
](https://www.jianshu.com/p/ff201019355a)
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