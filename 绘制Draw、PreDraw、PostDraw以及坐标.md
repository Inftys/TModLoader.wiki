## 绘制Draw、PreDraw、PostDraw

参考：[简单绘制](https://fs49.org/2021/12/22/%e7%ae%80%e5%8d%95%e7%bb%98%e5%88%b6/)


首先要了解两个概念：屏幕坐标和世界坐标
![](https://i.328888.xyz/2023/01/28/jlgVv.png)

```cs
Vector2 screenPosition; //屏幕坐标也是一个向量
```

![](https://i.328888.xyz/2023/01/28/jl5oE.png)

绘制使用的为**屏幕坐标**，但玩家、npc或弹幕的坐标都是基于**世界坐标**所表示。因此需要转化二者。

![](https://i.328888.xyz/2023/01/28/jwUsp.png)

如图，不难看出，我们需要的$\vec{BA} $为物体A的屏幕坐标。

根据$\vec{BA} =\vec{CA} -\vec{CB}$，我们可以这样写：
```cs
Vector2 vel = A.Center - Main.screenPosition
```

暂且这么多（