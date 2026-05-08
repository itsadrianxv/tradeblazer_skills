---
title: "Na2Sum-二维数组的元素求和"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=532"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "532"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na2Sum-二维数组的元素求和

### Na2Sum-二维数组的元素求和

```cpp
Numeric Na2Sum(ArrayRef<Array<Numeric>> a)
```

**说明：**

> 二维数组的元素求和。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 二维数组元素的和 |

**示例：**

```cpp
Vars
    Array<Array<Numeric>> arr;
Events
    OnInit()
    {
        arr = [[-1,-2,-3,-4],[1,2,3,4],[-5,-6,-7,-8],[5,6,7,10]];
        Numeric val = Na2Sum(arr);//二维数组的元素求和
        Print("Na2Sum,value:" + Text(val));
    }
```

**输出：**

> Na2Sum,value:2
