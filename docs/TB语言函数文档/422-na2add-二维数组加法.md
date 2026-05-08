---
title: "Na2Add-二维数组加法"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=422"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "422"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na2Add-二维数组加法

### Na2Add-二维数组加法

```cpp
void Na2Add(ArrayRef<Array<Numeric>> a, ArrayRef<Array<Numeric>> b, ArrayRef<Array<Numeric>> ab)
```

**说明：**

> 二维数组的加法。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组a |
| b      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组b |
| ab     | ArrayRef<Array&lt;Numeric&gt;> | a和b的求和 |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Array<Numeric>> leftArr;
    Array<Array<Numeric>> rightArr;
Events
    OnInit()
    {
        leftArr = [[-1,-2,-3,-4],[1,2,3,4],[-5,-6,-7,-8],[5,6,7,8]];
        rightArr = [[-19,-18,-17,-16],[19,18,17,16],[-15,-14,-13,-12],[15,14,13,12]];
        Array<Array<Numeric>> arr;
        Na2Add(leftArr, rightArr, arr);//二维数组的加法
        Print("Na2Add,arr:" + TextArray(arr));
    }
```

**输出：**

> Na2Add,arr:[[-20,-20,-20,-20],[20,20,20,20],[-20,-20,-20,-20],[20,20,20,20]]
