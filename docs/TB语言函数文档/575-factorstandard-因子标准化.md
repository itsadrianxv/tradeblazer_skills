---
title: "FactorStandard-因子标准化"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=575"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "575"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FactorStandard-因子标准化

### FactorStandard-因子标准化

```cpp
Numeric FactorStandard(ArrayRef<Numeric> factor,Numeric delrate,Numeric nanvalue,ArrayRef<Numeric> factor1);
```

**说明：**

> 因子标准化是指对因子序列的样本进行标准化处理，其中对偏离样本均值的样本，缺失值等都要处理。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| factor   | ArrayRef&lt;Numeric&gt; | 因子序列 |
| delrate  | Numeric | 最大偏离度 |
| nanvalue | Numeric | 缺失值处理 |
| factor1  | ArrayRef&lt;Numeric&gt; | 标准化之后的因子 |

**返回值：**Numeric

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> factor = [1,2,3,4,5,6,7,8,9,10];
        Array<Numeric> factor1;
        Numeric ret = FactorStandard(factor, 5, 2, factor1);//因子标准化
        Print("FactorStandard,ret:" + Text(ret) + ",factor1:" + TextArray(factor1));
    }
```

**输出：**

> FactorStandard,ret:0,factor1:[-1.566699,-1.218544,-0.870388,-0.522233,-0.174078,0.174078,0.522233,0.870388,1.218544,1.566699]
