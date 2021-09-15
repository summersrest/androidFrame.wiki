**_以下为一些样例，其他类型跳转按规律编写即可，或者按照业务逻辑自行封装。_**
- 启动一个Activity
```java
ActivityUtils.startActivity(activity,  Class<?>);
```

- 启动一个Activity并关闭当前Activity
```java
ActivityUtils.startActivityAndFinish(activity,  Class<?>);
```

- 启动一个Activity并传递int类型数据
```java
ActivityUtils.startActivity(activity,  Class<?>, int);
```

- 启动一个Activity传递int类型数据并关闭Activity
```java
ActivityUtils.startActivityAndFinish(activity,  Class<?>, int);
```

- 启动一个Activity并传递String类型数据
```java
ActivityUtils.startActivity(activity,  Class<?>, String);
```

- 启动一个Activity传递String类型数据并关闭Activity
```java
ActivityUtils.startActivityAndFinish(activity,  Class<?>, String);
```

- 启动一个Activity并传递Serializable类型数据
```java
ActivityUtils.startActivity(activity,  Class<?>, Serializable);
```

- 启动一个Activity传递Serializable类型数据并关闭Activity
```java
ActivityUtils.startActivityAndFinish(activity,  Class<?>, Serializable);
```

- 启动一个Activity并且获取返回数据
```java
ActivityUtils.startActivityForResult(activity,  Class<?>, requestCode);
```

- 启动一个Activity并且清空栈内所有Activity
```java
ActivityUtils.startActivityAndClear(activity,  Class<?>);
```
