---
title: "FactorPure-因子提纯"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=576"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "576"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FactorPure-因子提纯

### FactorPure-因子提纯

```cpp
Numeric FactorPure(ArrayRef<Array<Numeric>> factor,Integer tj,ArrayRef<Numeric> res)
```

**说明：**

> 因子提纯是把指定列向量对其它列向量做回归，剔除指定列向量中其它列向量的成分，最后取回归项的残差作为新的因子向量。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| factor | ArrayRef<Array&lt;Numeric&gt;> | 每一列是一个因子 |
| tj     | Integer | 需要提纯的指定列的因子 |
| res    | ArrayRef&lt;Numeric&gt; | 提纯后的残差序列 |

**返回值：**Numeric

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> factor = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        Array<Numeric> res;
        Numeric ret = FactorPure(factor, 1, res);//因子提纯
        Print("FactorPure,ret:" + Text(ret) + ",res:" + TextArray(res));
    }
```

**输出：**

> FactorPure,ret:0,res:[1.915152,3.745455,-0.424242,-0.593939,-0.763636]
