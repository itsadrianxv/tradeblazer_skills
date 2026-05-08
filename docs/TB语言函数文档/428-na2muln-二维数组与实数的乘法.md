---
title: "Na2Muln-二维数组与实数的乘法"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=428"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "428"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na2Muln-二维数组与实数的乘法

### Na2Muln-二维数组与实数的乘法

```cpp
void Na2Muln(ArrayRef<Array<Numeric>> a, Numeric n, ArrayRef<Array<Numeric>> ab)
```

**说明：**

> 二维数组与实数的乘法。<br>
> v1.3.3.1.p1版本新增。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组a |
| n      | Numeric | 实数n |
| ab     | ArrayRef<Array&lt;Numeric&gt;> | a和n的乘积 |

**返回值：** 无

**示例：**

```cpp
Vars
    Array<Array<Numeric>> leftArr;
Events
    OnInit()
    {
        leftArr = [[-1,-2,-3,-4],[1,2,3,4],[-5,-6,-7,-8],[5,6,7,8]];
        Numeric right = 10;
        Array<Array<Numeric>> arr;
        Na2Muln(leftArr, right, arr);//二维数组与实数的乘法。
        Print("Na2Muln,arr:" + TextArray(arr));
        right = -2.5;
        Na2Muln(leftArr, right, arr);//二维数组与实数的乘法。
        Print("Na2Muln,arr:" + TextArray(arr));
    }
```

**输出：**

> Na2Muln,arr:[[-10,-20,-30,-40],[10,20,30,40],[-50,-60,-70,-80],[50,60,70,80]]<br>
> Na2Muln,arr:[[2.5,5,7.5,10],[-2.5,-5,-7.5,-10],[12.5,15,17.5,20],[-12.5,-15,-17.5,-20]]
