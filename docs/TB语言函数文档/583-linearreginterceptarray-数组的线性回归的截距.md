---
title: "LinearRegInterceptArray-数组的线性回归的截距"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=583"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "583"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearRegInterceptArray-数组的线性回归的截距

### LinearRegInterceptArray-数组的线性回归的截距

```cpp
Numeric LinearRegInterceptArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算数组的线性回归的截距。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的线性回归的截距 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = LinearRegInterceptArray(arr);//线性回归截距
        Print("LinearRegInterceptArray,value:" + Text(val));
    }
```

**输出：**

> LinearRegInterceptArray,value:10
