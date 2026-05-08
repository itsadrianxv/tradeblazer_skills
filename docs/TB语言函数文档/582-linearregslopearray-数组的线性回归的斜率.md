---
title: "LinearRegSlopeArray-数组的线性回归的斜率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=582"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "582"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearRegSlopeArray-数组的线性回归的斜率

### LinearRegSlopeArray-数组的线性回归的斜率

```cpp
Numeric LinearRegSlopeArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算数组的线性回归的斜率。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的线性回归的斜率 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = LinearRegSlopeArray(arr);//线性回归斜率
        Print("LinearRegSlopeArray,value:" + Text(val));
        arr = [18,47,18,31,27,29,28,30,29,31];
        val = LinearRegSlopeArray(arr);//线性回归斜率
        Print("LinearRegSlopeArray,value:" + Text(val));
    }
```

**输出：**

> LinearRegSlopeArray,value:-1<br>
> LinearRegSlopeArray,value:-0.266667
