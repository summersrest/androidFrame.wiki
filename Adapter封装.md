**RecyclerView的Adapter编写时需要编写大量的ViewHolder，既繁琐又有很多重复代码，故对相关代码进行了封装优化，用非常简洁的方式完成adapter的编写。**
## 1. 引入
### 1、引入jitpack
```gradle
allprojects {
   repositories {
       maven { url 'https://jitpack.io' }
   }
}
```
### 2、添加
```gradle
implementation 'com.github.summersrest:SimpleAdapter:v1.0.1'
```
## 2. 使用
### 1、单布局使用
```java
recyclerView.setAdapter(new BaseAdapter<ItemMainBinding, String>(this, list) {

            @Override
            protected ItemMainBinding getViewBinding(int viewType, LayoutInflater layoutInflater, ViewGroup parent) {
                return ItemMainBinding.inflate(layoutInflater, parent, false);
            }

            @Override
            protected void onBind(Context context, ViewHolder<ItemMainBinding> holder, String item, int position) {
                holder.binding.tvText.setText(item);
            }
        });
```

**点击事件**
```java
adapter.setOnItemClickListener(new SimpleOnItemClickListener<ItemBean>() {
            @Override
            public void onItemClick(View view, ItemBean item, int position) {
                
            }
        });
```

### 2、多布局使用方法
```java
MultipleAdapter<ItemBean> multipleAdapter = new MultipleAdapter<>(this, datas);
multipleAdapter.add(new LeftEntrust());
multipleAdapter.add(new RightEntrust());
viewBinding.recyclerView.setAdapter(multipleAdapter);
multipleAdapter.setOnItemClickListener(new SimpleOnItemClickListener<ItemBean>() {
    @Override
public void onItemClick(View view, ItemBean item, int position) {
        Toast.makeText(MainActivity.this, item.getTitie(), Toast.LENGTH_SHORT).show();
    }
});
```

**Entrust**
```java
public class LeftEntrust implements Entrust<ItemMainLeftBinding, ItemBean> {
    @Override
    public ViewBinding getViewBinding(LayoutInflater layoutInflater, ViewGroup parent) {
        return ItemMainLeftBinding.inflate(layoutInflater, parent, false);
    }

    @Override
    public boolean isThisType(ItemBean itemBean) {
       return (itemBean.getType() == 0);
    }

    @Override
    public void onBind(Context context, ViewHolder<ItemMainLeftBinding> holder, ItemBean item, int position) {
        holder.binding.tvTextLeft.setText(item.getTitie());
    }
}
```


封装库：https://github.com/summersrest/SimpleAdapter