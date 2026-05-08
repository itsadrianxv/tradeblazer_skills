---
title: "HarmonicMeanArray-数组的调和平均数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=539"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "539"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# HarmonicMeanArray-数组的调和平均数

### HarmonicMeanArray-数组的调和平均数

```cpp
Numeric HarmonicMeanArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组所有元素的调和平均数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求调和平均数的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组所有元素的调和平均数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = HarmonicMeanArray(arr);//求数组的调和平均数
        Print("HarmonicMeanArray,value:" + Text(val));
    }
```

**输出：**

> HarmonicMeanArray,value:3.414172
