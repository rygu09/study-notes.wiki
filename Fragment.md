[Android Fragment应用实战，使用碎片向ActivityGroup说再见](http://blog.csdn.net/guolin_blog/article/details/13171191)

[Android手机平板两不误，使用Fragment实现兼容手机和平板的程序](http://blog.csdn.net/guolin_blog/article/details/8744943)

[Android官方提供的支持不同屏幕大小的全部方法](http://blog.csdn.net/guolin_blog/article/details/8830286)

使用size限定符 如 res/layout-large/main.xml

使用Smallest-width  如 res/layout-sw600dp/main.xml

使用布局别名

- res/layout/main.xml, single-pane布局
- res/layout/main_twopanes.xml, two-pane布局

加入以下两个文件：

res/values-large/layout.xml:

```
<resources>  
    <item name="main" type="layout">@layout/main_twopanes</item>  
</resources> 
```
res/values-sw600dp/layout.xml:

```
<resources>  
    <item name="main" type="layout">@layout/main_twopanes</item>  
</resources>
```