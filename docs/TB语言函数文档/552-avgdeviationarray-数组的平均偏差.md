---
title: "AvgDeviationArray-数组的平均偏差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=552"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "552"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AvgDeviationArray-数组的平均偏差

### AvgDeviationArray-数组的平均偏差

```cpp
Numeric AvgDeviationArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组的平均偏差。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求平均偏差的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组的平均偏差 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = AvgDeviationArray(arr);//求数组的平均偏差
        Print("AvgDeviationArray,value:" + Text(val));
    }
```

**输出：**

> AvgDeviationArray,value:2.5
