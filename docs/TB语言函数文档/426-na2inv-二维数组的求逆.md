---
title: "Na2Inv-二维数组的求逆"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=426"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "426"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na2Inv-二维数组的求逆

### Na2Inv-二维数组的求逆

```cpp
Numeric Na2Inv(ArrayRef<Array<Numeric>> a, ArrayRef<Array<Numeric>> ab);
```

**说明：**

> 二维数组的求逆。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef<Array&lt;Numeric&gt;> | 二维数组a |
| ab     | ArrayRef<Array&lt;Numeric&gt;> | a的逆矩阵 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 为0，表示矩阵可以正常求逆；为-1，表示矩阵不可以正常求逆 |

**示例：**

```cpp
Vars
    Array<Array<Numeric>> baseArr;
Events
    OnInit()
    {
        baseArr = [[-1,-2,-3,-4],[1,2,3,4],[-5,-6,-7,-8],[5,6,7,10]];
        Array<Array<Numeric>> arr;
        Numeric val = Na2Inv(baseArr, arr);//二维数组的求逆
        Print("Na2Inv,value:" + Text(val) + ",arr:" + TextArray(arr));
        baseArr = [[-1,3,-7,10],[-7,-3,5,10],[3,1,-1,2],[1,1,-1,2]];
        val = Na2Inv(baseArr, arr);//二维数组的求逆
        Print("Na2Inv,value:" + Text(val) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> Na2Inv,value:-1,arr:[]<br>
> Na2Inv,value:0,arr:[[0,0,0.5,-0.5],[-0.277778,-0.055556,-1.166667,2.833333],[-0.222222,0.055556,-0.333333,1.166667],[0.027778,0.055556,0.166667,-0.083333]]
