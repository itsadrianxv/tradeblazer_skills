---
title: "StandardDevArray-数组的标准差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=547"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "547"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StandardDevArray-数组的标准差

### StandardDevArray-数组的标准差

```cpp
Numeric StandardDevArray(ArrayRef<Numeric> arr, Numeric DataType)
```

**说明：**

> 计算指定数组的标准差。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr      | ArrayRef&lt;Numeric&gt; | 用于求估计方差的数值型数组 |
| DataType | Numeric | 求标准差的类型，1 – 求总体方差，2 – 求样本方差 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组的标准差 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = StandardDevArray(arr, 1);//求数组的标准差
        Print("StandardDevArray total,value:" + Text(val));
        val = StandardDevArray(arr, 2);//求数组的标准差
        Print("StandardDevArray sample,value:" + Text(val));
    }
```

**输出：**

> StandardDevArray total,value:2.872281<br>
> StandardDevArray sample,value:3.02765
