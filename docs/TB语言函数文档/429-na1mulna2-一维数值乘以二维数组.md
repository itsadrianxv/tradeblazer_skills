---
title: "Na1MulNa2-一维数值乘以二维数组"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=429"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "429"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1MulNa2-一维数值乘以二维数组

### Na1MulNa2-一维数值乘以二维数组

```cpp
void Na1MulNa2(ArrayRef<Numeric> a, ArrayRef<Array<Numeric>> b, ArrayRef<Numeric> ab)
```

**说明：**

> 一维数值乘以二维数组。<br>
> v1.3.3.1.p1版本新增。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef&lt;Numeric&gt; | 一维数组a |
| b      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组b |
| ab     | ArrayRef&lt;Numeric&gt; | a和b的乘积 |

**返回值：** 无

**示例：**

```cpp
Vars
    Array<Numeric> leftArr;
    Array<Array<Numeric>> rightArr;
Events
    OnInit()
    {
        leftArr = [-1,-2];
        rightArr = [[1,2],[5,6]];
        Array<Numeric> arr;
        Na1MulNa2(leftArr, rightArr, arr);//一维数值乘以二维数组
        Print("Na1MulNa2,arr:" + TextArray(arr));
        ArrayClear(arr);
        leftArr = [1,2];
        Na1MulNa2(leftArr, rightArr, arr);//一维数值乘以二维数组
        Print("Na1MulNa2,arr:" + TextArray(arr));
    }
```

**输出：**

> Na1MulNa2,arr:[-11,-14]<br>
> Na1MulNa2,arr:[11,14]
