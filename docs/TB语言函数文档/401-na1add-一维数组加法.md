---
title: "Na1Add-一维数组加法"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=401"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "401"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1Add-一维数组加法

### Na1Add-一维数组加法

```cpp
Numeric Na1Add(ArrayRef<Numeric> a,ArrayRef<Numeric> b,ArrayRef<Numeric> ab)
```

**说明：**

> 求两个数组对应元素的和

**参数：**

| 参数名 | 类型  | 说明                 |
| ------ | ----- | -------------------- |
| a      | Array | 待运算的一维数组     |
| b      | Array | 待运算的一维数组     |
| ab     | Array | 按元素相加的结果数组 |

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
        Numeric val = Na1Add(leftArray, rightArray, arr);//一维数组加法
        Print("数组相加结果,value:" + Text(val) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> 数组相加结果,value:0,arr:[19,19,19,19,19,19,19,19,19,19]
