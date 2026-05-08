---
title: "QuadProg-二次规划问题最优解"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=587"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "587"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# QuadProg-二次规划问题最优解

### QuadProg-二次规划问题最优解

```cpp
Numeric QuadProg(ArrayRef<Array<Numeric>> H, ArrayRef<Numeric> f, Array<Array<Numeric>> A, Array<Numeric> B, Array<Array<Numeric>> Aeq, Array<Numeric> Beq, ArrayRef<Numeric> x)
```

**说明：**

> 二次规划问题最优解。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| H      | ArrayRef<Array&lt;Numeric&gt;> | 二维实数数组，表示二次项目标函数系数，为对称矩阵 |
| f      | ArrayRef&lt;Numeric&gt; | 一维实数数组，表示二次规划模型的目标函数系数 |
| A      | Array<Array&lt;Numeric&gt;> | <div style="width: 450pt">二维实数数组，表示二次规划模型的带"<="约束方程系数矩阵，如果是带">="，则将方程两边同乘以"-1" </div> |
| B      | Array&lt;Numeric&gt; | 一维实数数组，表示二次规划模型带"<="约束方程的约束值 |
| Aeq    | Array<Array&lt;Numeric&gt;> | 二维实数数组，表示二次规划模型带"="约束方程系数矩阵 |
| Beq    | Array&lt;Numeric&gt; | 一维实数数组，表示二次规划模型带"="约束方程的约束值 |
| x      | ArrayRef&lt;Numeric&gt; | 一维实数数组，表示初始值和结果值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 0表示成功，非0表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> Hi = [[4.0,1.0],[1.0,2.0]];
        Array<Numeric> f = [1.0,1.0];
        Array<Array<Numeric>> A = [[-1.0,0.0],[0.0,-1.0]];
        Array<Numeric> B = [0.0,0.0];
        Array<Array<Numeric>> Aeq = [[1.0],[1.0]];
        Array<Numeric> Beq = [1.0];
        Array<Numeric> x;
        Numeric ret = QuadProg(Hi, f, A, B, Aeq, Beq, x);//二次规划函数
        Print("QuadProg,ret:" + Text(ret) + ",x:" + TextArray(x));
    }
```
