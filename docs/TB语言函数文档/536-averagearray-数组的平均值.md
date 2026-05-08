---
title: "AverageArray-数组的平均值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=536"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "536"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AverageArray-数组的平均值

### AverageArray-数组的平均值

```cpp
Numeric AverageArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组所有元素的平均值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求平均值的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的平均值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [0,1,2,3,4,5,6,7,8,9];
        Numeric val = AverageArray(arr);//求数组的平均值
        Print("AverageArray,value:" + Text(val));
    }
```

**输出：**

> AverageArray,value:4.5
