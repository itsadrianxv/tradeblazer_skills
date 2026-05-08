---
title: "Diag-二维数组主对角线元素提取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=427"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "427"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Diag-二维数组主对角线元素提取

### Diag-二维数组主对角线元素提取

```cpp
Numeric Diag(ArrayRef<Array<Numeric>> a,ArrayRef<Numeric> diag1)
```

**说明：**

> 提取矩阵主对角线元素。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 原始数组 |
| diag1  | ArrayRef&lt;Numeric&gt;| 主对角线元素数组 |

**返回值：**Numeric

**示例：**

```cpp
Vars
    Array<Array<Numeric>> baseArr;
Events
    OnInit()
    {
        baseArr = [[-1,-2,-3,-4],[1,2,3,4],[-5,-6,-7,-8],[5,6,7,10]];
        Array<Numeric> arr;
        Numeric val = Diag(baseArr, arr);//提取矩阵主对角线元素
        Print("Diag,value:" + Text(val) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> Diag,value:0,arr:[-1,2,-7,10]
