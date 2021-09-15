**RecyclerView开发中使用必不可少，但是使用时每次都要设置`LayoutManager`，而且设置分割线更是啰嗦。故针对网络上的优秀封装库进行了AndroidX的改造。所有设置都可以一行代码搞定**
### 1. 导入
```java
implementation 'com.github.summersrest:simple_recycler_view:v1.0.0'
```
### 2. 使用
```xml
<com.sum.simple.SimpleRecyclerView
    android:id="@+id/rv"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:rv_divider_color="#f00"				//设置纯色分割线颜色（还可以设置图片分割线）
    app:rv_divider_size="10dp"				//设置分割线大小
    app:rv_orientation="vertical"			//设置列表控件的方向
    app:rv_default_animator_open="true"		//设置是否开启局部刷新动画（不设置默认关闭）
    app:rv_type="grid"/>					//设置列表类型（列表/网格、瀑布流）
```
### 3. 设置属性
* 设置方向

//xml方式（有三种选择：grid、stagger）
```xml
app:rv_type="" 
```
//代码方式(有三种选择：TYPE_GRID、TYPE_STAGGER)
```java
viewBinding.recyclerView.setType(SimpleRecyclerView.TYPE_XX);
```

* 设置列数

//xml方式
```xml
app:rv_column="2"
```
//代码方式
```java
viewBinding.recyclerView.setColumn(2);
```

* 设置分割线

1、纯色分割线

//xml方式
```xml
app:rv_divider_color="#f00"
app:rv_divider_size="10dp" 
```
//代码方式
```java
viewBinding.recyclerView.setDividerColor();
viewBinding.recyclerView.setDividerSize();
```

2、图片分割线

//xml方式
```xml
app:rv_divider_drawable="@mipmap/ic_launcher"
app:rv_divider_size="10dp" 
```
//代码方式
```java
viewBinding.recyclerView.setDividerDrawable();
viewBinding.recyclerView.setDividerSize();
```

* 动画的开启与关闭

//xml方式
```xml
app:rv_default_animator_open="true"
```

//代码方式
```java
//打开默认局部刷新动画
viewBinding.recyclerView.openDefaultAnimator();
//关闭默认局部刷新动画
viewBinding.recyclerView.closeDefaultAnimator();
```

### 4. 事件

* 滚动
```java
//滚动：
viewBinding.recyclerView.moveToPosition(position);
//平滑滚动：
viewBinding.recyclerView.smoothMoveToPosition(position);
```

* 滚动监听
```java
viewBinding.recyclerView.setOnScrollListenerExtension(new SimpleRecyclerView.OnScrollListenerExtension() {
            @Override
            public void onScrollStateChanged(RecyclerView recyclerView, int newState) {
                
            }

            @Override
            public void onScrolled(RecyclerView recyclerView, int dx, int dy) {

            }
        });
```


封装库：https://github.com/summersrest/simple_recycler_view