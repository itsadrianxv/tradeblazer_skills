---
title: "KurtosisArray-数组的峰度系数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=558"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "558"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# KurtosisArray-数组的峰度系数

### KurtosisArray-数组的峰度系数

```cpp
Numeric KurtosisArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组的峰度系数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求峰度系数的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组的峰度系数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = KurtosisArray(arr);//求数组的峰度系数 
        Print("KurtosisArray,value:" + Text(val));
        arr = [18,47,18,31,27,29,28,30,29,31];
        val = KurtosisArray(arr);//求数组的峰度系数，正态分布的峰度系数为3
        Print("KurtosisArray,value:" + Text(val));
        arr = [18,47,18,31,27,29,28,30,29,31,28,29,30,31,30,29];
        val = KurtosisArray(arr);//求数组的峰度系数 
        Print("KurtosisArray,value:" + Text(val));
    }
```

**输出：**

> KurtosisArray,value:-1.2<br>
> KurtosisArray,value:2.869761<br>
> KurtosisArray,value:4.981403
