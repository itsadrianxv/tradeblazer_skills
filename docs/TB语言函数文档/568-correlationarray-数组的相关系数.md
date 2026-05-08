---
title: "CorrelationArray-数组的相关系数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=568"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "568"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CorrelationArray-数组的相关系数

### CorrelationArray-数组的相关系数

```cpp
Numeric CorrelationArray(ArrayRef<Numeric> arr1, ArrayRef<Numeric> arr2)
```

**说明：**

> 计算两个数组的相关系数;<br>
> 要求两个数组的大小相同，返回0时为无效的值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr1   | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组1 |
| arr2   | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组2 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 两个数组的相关系数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> leftArray = [1,2,3,4,5,6,7,8,9,10];
        Array<Numeric> rightArray = [11,12,13,14,15,16,17,18,19,20];
        Numeric val = CorrelationArray(leftArray, rightArray);
        Print("CorrelationArray,value:" + Text(val));
        rightArray = [18,47,18,31,27,29,28,30,29,31];
        val = CorrelationArray(leftArray, rightArray); 
        Print("CorrelationArray,value:" + Text(val));
    }
```

**输出：**

> CorrelationArray,value:1<br>
> CorrelationArray,value:0.111111
