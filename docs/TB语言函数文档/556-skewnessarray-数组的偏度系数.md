---
title: "SkewnessArray-数组的偏度系数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=556"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "556"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SkewnessArray-数组的偏度系数

### SkewnessArray-数组的偏度系数

```cpp
Numeric SkewnessArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组的偏度系数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求偏度系数的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组的偏度系数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = SkewnessArray(arr);//求数组的偏度系数
        Print("SkewnessArray,value:" + Text(val));
        arr = [1,2,4,7,11,16,22,29,37,46];
        val = SkewnessArray(arr);//求数组的偏度系数
        Print("SkewnessArray,value:" + Text(val));
        arr = [1,10,18,25,31,36,40,43,45,46];
        val = SkewnessArray(arr);//求数组的偏度系数
        Print("SkewnessArray,value:" + Text(val));
    }
```

**输出：**

> SkewnessArray,value:0<br>
> SkewnessArray,value:0.731889<br>
> SkewnessArray,value:-0.731889
