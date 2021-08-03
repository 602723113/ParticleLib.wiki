# 为啥要写这个东西
以前我们想管理特效的时候会发现，东西太多，顾不过来，那么特效组就油然而生了  

它可以帮我们管理组内的所有特效，并可以直接 放大缩小或旋转 组内的所有特效，同时也可以将 特效组 attachEntity, 以达到实施跟随的目的
# 先来个简单的
```java
Astroid astroid = (Astroid) new Astroid(player.getLocation())
        .setParticle(Particle.FIREWORKS_SPARK);

Circle circle = new Circle(player.getLocation());
circle.setStep(20D);

EffectGroup effectGroup = new EffectGroup()
        .addEffect(circle)
        .addEffect(astroid)
        .setPeriod(1L) // 设置显示间隔
        .scale(2) // 放大两倍
        .rotate(45) // 逆时针旋转45°
        .attachEntity(player) // 将特效组绑定至玩家上, 并自动跟随玩家
        .alwaysShowAsync(); // 将自动持续的显示特效组内的特效
```
在上方的代码中我们创建了Astroid和Circle, 并且创建了一个特效组  

通过 addEffect 方法我们可以将这两个特效都丢到特效组内进行管理

在特效组中, 我们做了一些特别的操作, 进而可以得到下面这张图片里的效果 

![EffectGroup.png](https://i.loli.net/2021/08/03/XmnPY6vyIAH7skD.png)

# 一些注意事项
- 若我们在特效组内调用 alwaysPlay 或 alwaysPlayAsync 则特效组只会播放已经实现了 Playable 的 **可播放特效**
- 若我们之间设置特效组的origin, 则所有的特效的origin都会随着改变
- scale和rotate方法是会作用到所有特效上的