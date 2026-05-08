---
title: "Na1Div-一维数组除法"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=405"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "405"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1Div-一维数组除法

### Na1Div-一维数组除法

```cpp
Numeric Na1Div(ArrayRef<Numeric> a,ArrayRef<Numeric> b,ArrayRef<Numeric> ab)
```

**说明：**

> 求两个数组对应元素的商

**参数：**

| 参数名 | 类型  | 说明                 |
| ------ | ----- | -------------------- |
| a      | Array | 待运算的一维数组     |
| b      | Array | 待运算的一维数组     |
| ab     | Array | 按元素相除的结果数组 |

**返回值：**

| 类型    | 说明                |
| ------- | ------------------- |
| Numeric | 恒定返回0，扩展保留 |

**示例：**

```cpp
Vars
    Array<Numeric> leftArray;
    Array<Numeric> rightArray;
Events
    OnInit()
    {
        leftArray = [0,1,2,3,4,5,6,7,8,9];
        rightArray = [19,18,17,16,15,14,13,12,11,10];
        Array<Numeric> arr;
        Numeric val = Na1Div(leftArray, rightArray, arr);//一维数组加法
        Print("数组相除结果,value:" + Text(val) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> 数组相除结果,value:0,arr:[0,0.055556,0.117647,0.1875,0.266667,0.357143,0.461538,0.583333,0.727273,0.9]
