---
title: "MedianArray-数组的中位数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=541"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "541"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MedianArray-数组的中位数

### MedianArray-数组的中位数

```cpp
Numeric MedianArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组所有元素的中位数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求中位数的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组所有元素的中位数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = MedianArray(arr);//求数组的中位数
        Print("MedianArray,value:" + Text(val));
    }
```

**输出：**

> MedianArray,value:5.5
