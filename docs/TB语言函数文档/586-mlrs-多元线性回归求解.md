---
title: "MLRS-多元线性回归求解"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=586"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "586"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MLRS-多元线性回归求解

### MLRS-多元线性回归求解

```cpp
Numeric MLRS(ArrayRef<Array<Numeric>> a, ArrayRef<Array<Numeric>> b, ArrayRef<Array<Numeric>> x, ArrayRef<Numeric> tvalues, ArrayRef<Numeric> res)
```

**说明：**

> 多元线性回归的求解，目标方程形式：ax+res=b。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 方程组等号左边的系数 |
| b      | ArrayRef<Array&lt;Numeric&gt;> | 方程组等号右边的数值 |
| x      | ArrayRef<Array&lt;Numeric&gt;> | 方程组的解 |
| tvalues | ArrayRef&lt;Numeric&gt; | 回归的T值 |
| res    | ArrayRef&lt;Numeric&gt; | 回归的残差 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 返回值是0，表示可以正常求解；如果返回值-1，表示不可以正常求解。 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> a = [[30.2,33.1],[31.9,34.8],[32.7,35.6]];
        Array<Array<Numeric>> b = [[13.5],[12.4],[11.3]];
        Array<Array<Numeric>> x;
        Array<Numeric> tvalues;
        Array<Numeric> res;
        Numeric ret = MLRS(a,b,x,tvalues,res);//多元线性回归求解
        Print("MLRS,ret:" + Text(ret) + ",x:" + TextArray(x) + ",tvalues:" + TextArray(tvalues) + ",res:" + TextArray(res));
    }
```

**输出：**

> MLRS,ret:0,x:[[-14.311297],[13.467739]],tvalues:[-6.858083,7.04551],res:[-0.080982,0.253067,-0.172086]
