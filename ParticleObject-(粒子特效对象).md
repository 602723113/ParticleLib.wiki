# 首先要说的
基本上所有的**特效类**都已经继承了 ParticleObject 这个类, 首先来说介绍一下这个类的几个自带的方法
### ParticleObject#alwaysShow
可以使得当前的特效一直进行显示, 只不过 ParticleLib 会占用主线程来执行计算

### ParticleObject#alwaysShowAsync
跟 alwaysShow 一样, 只不过 ParticleLib 会使用异步的方式来执行计算并显示特效

### ParticleObject#turnOffTask
目的是关闭当前一直在显示的特效

### ShowType
如果你想指定当前显示特效是 Sync 还是 Async , 你可以使用 getShowType 的方法来获取

# 基础特效
## Line(线)
```java
Line line = new Line();
```

## Arc(弧)


# 一般特效
## Circle(圆)

## Sphere(球)