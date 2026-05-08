---
title: "Na2Abs-二维数组绝对值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=421"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "421"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na2Abs-二维数组绝对值

### Na2Abs-二维数组绝对值

```cpp
void Na2Abs(ArrayRef<Array<Numeric>> a, ArrayRef<Array<Numeric>> ab)
```

**说明：**

> 二维数组的绝对值

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 输入参数二维数组a |
| ab     | ArrayRef<Array&lt;Numeric&gt;> | 返回a的绝对值 |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Array<Numeric>> baseArr;
Events
    OnInit()
    {
        baseArr = [[-1,-2,-3,-4],[1,2,3,4],[-5,-6,-7,-8],[5,6,7,8]];
        Array<Array<Numeric>> arr;
        Na2Abs(baseArr, arr);//二维数组的绝对值
        Print("Na2Abs,arr:" + TextArray(arr));
    }
```

**输出：**

> Na2Abs,arr:[[1,2,3,4],[1,2,3,4],[5,6,7,8],[5,6,7,8]]
