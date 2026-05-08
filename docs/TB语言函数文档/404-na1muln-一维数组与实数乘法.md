---
title: "Na1Muln-一维数组与实数乘法"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=404"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "404"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1Muln-一维数组与实数乘法

### Na1Muln-一维数组与实数乘法

```cpp
Numeric Na1Muln(ArrayRef<Numeric> a,Numeric n,ArrayRef<Numeric> ab)
```

**说明：**

> 求数组元素与实数乘积

**参数：**

| 参数名 | 类型    | 说明                 |
| ------ | ------- | -------------------- |
| a      | Array   | 待运算的一维数组     |
| n      | Numeric | 待运算实数           |
| ab     | Array   | 按元素相乘的结果数组 |

**返回值：**

| 类型    | 说明                |
| ------- | ------------------- |
| Numeric | 恒定返回0，扩展保留 |

**示例：**

```cpp
Vars
    Array<Numeric> leftArray;
Events
    OnInit()
    {
        leftArray = [0,1,2,3,4,5,6,7,8,9];
        Array<Numeric> arr;
        Numeric val = Na1Muln(leftArray, 2.5, arr);//一维数组加法
        Print("数组实数相乘结果,value:" + Text(val) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> 数组实数相乘结果,value:0,arr:[0,2.5,5,7.5,10,12.5,15,17.5,20,22.5]
