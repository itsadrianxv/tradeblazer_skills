---
title: "LinearRegAngleArray-数组的线性回归的角度"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=581"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "581"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearRegAngleArray-数组的线性回归的角度

### LinearRegAngleArray-数组的线性回归的角度

```cpp
Numeric LinearRegAngleArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算数组的线性回归的角度。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的线性回归的角度 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = LinearRegAngleArray(arr);//线性回归角度
        Print("LinearRegAngleArray,value:" + Text(val));
    }
```

**输出：**

> LinearRegAngleArray,value:-0.785398
