---
title: "CovarArray-数组的协方差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=548"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "548"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CovarArray-数组的协方差

### CovarArray-数组的协方差

```cpp
Numeric CovarArray(ArrayRef<Numeric> arr1, ArrayRef<Numeric> arr2)
```

**说明：**

> 计算两个数组的协方差;<br>
> 要求两个数组的大小相同，返回-1时为无效的值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr1   | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组1 |
| arr2   | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组2 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 两个数组的协方差 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> leftArray = [1,2,3,4,5,6,7,8,9,10];
        Array<Numeric> rightArray = [11,12,13,14,15,16,17,18,19,20];
        Numeric val = CovarArray(leftArray, rightArray);//求数组的协方差
        Print("CovarArray,value:" + Text(val));
        rightArray = [11,13,15,17,19,21,23,25,27,29];
        val = CovarArray(leftArray, rightArray);//求数组的协方差
        Print("CovarArray,value:" + Text(val));
    }
```

**输出：**

> CovarArray,value:8.25<br>
> CovarArray,value:16.5
