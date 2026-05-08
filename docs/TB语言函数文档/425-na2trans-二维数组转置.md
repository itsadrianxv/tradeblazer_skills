---
title: "Na2Trans-二维数组转置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=425"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "425"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na2Trans-二维数组转置

### Na2Trans-二维数组转置 

```cpp
void Na2Trans(ArrayRef<Array<Numeric>> a, ArrayRef<Array<Numeric>> ab)
```

**说明：**

> 二维数组的转置。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组a |
| ab     | ArrayRef<Array&lt;Numeric&gt;> | a的转置矩阵 |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Array<Numeric>> baseArr;
Events
    OnInit()
    {
        baseArr = [[-1,-2,-3,-4],[1,2,3,4],[-5,-6,-7,-8],[5,6,7,10]];
        Array<Array<Numeric>> arr;
        Na2Trans(baseArr, arr);//二维数组的转置
        Print("Na2Trans,arr:" + TextArray(arr));
    }
```

**输出：**

> Na2Trans,arr:[[-1,1,-5,5],[-2,2,-6,6],[-3,3,-7,7],[-4,4,-8,10]]
