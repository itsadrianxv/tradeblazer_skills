---
title: "NormalCumDensityArray-数组的正态分布累计概率密度"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=564"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "564"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NormalCumDensityArray-数组的正态分布累计概率密度

### NormalCumDensityArray-数组的正态分布累计概率密度

```cpp
Numeric NormalCumDensityArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算数组的正态分布累计概率密度，数据无效时返回-1。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求正态分布累计概率密度的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的正态分布累计概率密度 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = NormalCumDensityArray(arr);//求数组的正态分布累计概率密度
        Print("NormalCumDensityArray,value:" + Text(val));
        arr = [18,47,18,31,27,29,28,30,29,31];
        val = NormalCumDensityArray(arr);//求数组的正态分布累计概率密度
        Print("NormalCumDensityArray,value:" + Text(val));
        arr = [18,47,18,31,27,29,28,30,29,31,28,29,30,31,30,29];
        val = NormalCumDensityArray(arr);//求数组的正态分布累计概率密度
        Print("NormalCumDensityArray,value:" + Text(val));
    }
```

**输出：**

> NormalCumDensityArray,value:0.0686<br>
> NormalCumDensityArray,value:0.089183<br>
> NormalCumDensityArray,value:0.038489<br>
