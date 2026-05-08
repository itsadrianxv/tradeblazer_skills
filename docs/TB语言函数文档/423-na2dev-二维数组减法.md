---
title: "Na2Dev-二维数组减法"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=423"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "423"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na2Dev-二维数组减法

### Na2Dev-二维数组减法

```cpp
void Na2Dev(ArrayRef<Array<Numeric>> a, ArrayRef<Array<Numeric>> b, ArrayRef<Array<Numeric>> ab)
```

**说明：**

> 二维数组的减法。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组a |
| b      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组b |
| ab     | ArrayRef<Array&lt;Numeric&gt;> | a和b的差 |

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
        Na2Dev(leftArr, rightArr, arr);//二维数组的减法
        Print("Na2Dev,arr:" + TextArray(arr));
    }
```

**输出：**

> Na2Dev,arr:[[18,16,14,12],[-18,-16,-14,-12],[10,8,6,4],[-10,-8,-6,-4]]
