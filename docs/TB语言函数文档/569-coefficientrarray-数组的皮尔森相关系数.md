---
title: "CoefficientRArray-数组的皮尔森相关系数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=569"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "569"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CoefficientRArray-数组的皮尔森相关系数

### CoefficientRArray-数组的皮尔森相关系数

```cpp
Numeric CoefficientRArray(ArrayRef<Numeric> arr1, ArrayRef<Numeric> arr2)
```

**说明：**

> 计算两个数组的皮尔森相关系数;<br>
> 要求两个数组的大小相同，返回-2时为无效的值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr1   | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组1 |
| arr2   | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组2 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 两个数组的皮尔森相关系数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> leftArray = [1,2,3,4,5,6,7,8,9,10];
        Array<Numeric> rightArray = [11,12,13,14,15,16,17,18,19,20];
        Numeric val = CoefficientRArray(leftArray, rightArray);
        Print("CoefficientRArray,value:" + Text(val));
        rightArray = [18,47,18,31,27,29,28,30,29,31];
        val = CoefficientRArray(leftArray, rightArray);
        Print("CoefficientRArray,value:" + Text(val));
    }
```

**输出：**

> CoefficientRArray,value:1<br>
> CoefficientRArray,value:0.100608
