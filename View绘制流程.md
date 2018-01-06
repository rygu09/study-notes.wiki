## view绘制流程

measure确定view的测量高/宽

layout确定view的最终高/宽，和四个顶点的位置

draw将view绘制到屏幕上

### 1 measure过程

原始view，通过measure完成测量

viewgroup，完成自身测量外，遍历调用所有子view的measure方法

MeasureSpec传给view的measure方法进行测量

#### 1、MeasureSpec类

DecorView的MeasureSpec由窗口尺寸和自身LayoutParams共同决定

普通View的MeasureSpec由父容器MeasureSpec的和自身的LayoutParams共同确定

MeasureSpec代表一个32位int值，高2位代表SpecMode（测量模式），低30位代表SpecSize（在某个测量模式下的规格大小）。

SpecMode有三种：

- **UNSPECIFIED** ：父容器不对View进行任何限制，要多大给多大，一般用于系统内部
- **EXACTLY**：父容器检测到View所需要的精确大小，这时候View的最终大小就是SpecSize所指定的值，对应LayoutParams中的match_parent和具体数值这两种模式
- **AT_MOST** ：对应View的默认大小，不同View实现不同，View的大小不能大于父容器的SpecSize，对应LayoutParams中的wrap_content

#### 2、ViewGroup的measure过程

ViewGroup是一个抽象类，**没有重写View的onMeasure**方法，但是它提供了一个measureChildren方法。这是因为**不同的ViewGroup子类有不同的布局特性**，导致他们的测量细节各不相同，比如LinearLayout和RelativeLayout,因此**ViewGroup没办法同一实现onMeasure方**法。

measureChildren方法的流程：

- 取出子View的LayoutParams
- 通过getChildMeasureSpec方法来创建子元素的MeasureSpec
- 将MeasureSpec直接传递给View的measure方法来进行测量

### 2 layout过程

layout的作用是ViewGroup用来确定子View的位置，当ViewGroup的位置被确定后，它会在onLayout中遍历所有的子View并调用其layout方法，在layout方法中，onLayout方法又会被调用。

layout方法确定View本身的位置，源码流程如下：

- setFrame确定View的四个顶点位置，即确定了View在父容器中的位置
- 调用onLayout方法，确定所有子View的位置，View和ViewGroup均没有真正实现onLayout方法

### 3 draw过程
View的绘制过程遵循如下几步：
- 绘制背景drawBackground(canvas)
- 绘制自己onDraw
- 绘制childrendispatchDraw遍历所有子View的draw方法
- 绘制装饰onDrawScrollBars

### 自定义view绘制
- values目录下创建自定义属性的xml文件
- 自定义View的构造方法中解析自定义属性的值
- 重写onmeasure onlayout ondraw
- 解决滑动冲突