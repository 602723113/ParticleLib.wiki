# 如何使用

# 一些例子
## 一般方程渲染器
```java
GeneralFunctionRenderer renderer = new GeneralFunctionRenderer(player.getLocation(), x -> {
    return (8 * Math.pow(1, 3)) / (Math.pow(x, 2) + (4 * Math.pow(1, 2)));
});
renderer.alwaysShowAsync();
```
## 参数方程渲染器
```java
ParametricFunctionRenderer renderer = new ParametricFunctionRenderer(player.getLocation(), t -> 2 * Math.pow(Math.cos(t), 3), t -> 2 * Math.pow(Math.sin(t), 3));
renderer.alwaysShowAsync();
ParametricFunctionRenderer renderer = new ParametricFunctionRenderer(player.getLocation(), Math::cos, Math::sin);
renderer.setDt(30);
renderer.alwaysShowAsync();
```
## 极坐标方程渲染器
```java
PolarEquationRenderer renderer1 = new PolarEquationRenderer(player.getLocation(), theta -> {
    return 1.5 * Math.sin(2 * theta);
});
renderer1.alwaysShowAsync();
```