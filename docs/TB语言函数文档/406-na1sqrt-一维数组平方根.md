---
title: "Na1Sqrt-一维数组平方根"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=406"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "406"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1Sqrt-一维数组平方根

### Na1Sqrt-一维数组平方根

```cpp
Numeric Na1Sqrt(ArrayRef<Numeric> a, ArrayRef<Numeric> ab)
```

**说明：**

> 求数组元素的平方根

**参数：**

| 参数名 | 类型  | 说明                         |
| ------ | ----- | ---------------------------- |
| a      | Array | 待求元素平方根数组           |
| ab     | Array | 每个元素求平方根后的结果数组 |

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
        Numeric val = Na1Sqrt(leftArray, arr);//一维数组的平方根
        Print("求平方根结果,value:" + Text(val) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> 求平方根结果,value:0,arr:[0,1,1.414214,1.732051,2,2.236068,2.44949,2.645751,2.828427,3]
