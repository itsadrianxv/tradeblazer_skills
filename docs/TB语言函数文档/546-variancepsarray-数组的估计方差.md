---
title: "VariancePSArray-数组的估计方差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=546"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "546"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# VariancePSArray-数组的估计方差

### VariancePSArray-数组的估计方差

```cpp
Numeric VariancePSArray(ArrayRef<Numeric> arr, Numeric DataType)
```

**说明：**

> 计算指定数组的估计方差。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr      | ArrayRef&lt;Numeric&gt; | 用于求估计方差的数值型数组 |
| DataType | Numeric | 求估计方差的类型，1 – 求总体方差，2 – 求样本方差 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组的估计方差 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = VariancePSArray(arr, 1);//求数组的估计方差
        Print("VariancePSArray total,value:" + Text(val));
        val = VariancePSArray(arr, 2);//求数组的估计方差
        Print("VariancePSArray sample,value:" + Text(val));
    }
```

**输出：**

> VariancePSArray total,value:8.25<br>
> VariancePSArray sample,value:9.166667
