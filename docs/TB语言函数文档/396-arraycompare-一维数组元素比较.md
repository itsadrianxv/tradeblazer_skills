---
title: "ArrayCompare-一维数组元素比较"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=396"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "396"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayCompare-一维数组元素比较

### ArrayCompare-一维数组元素比较

```cpp
Integer ArrayCompare(ArrayRef lh, Integer pos, ArrayRef rh, Integer startIndex, Integer count)
```

**说明：**

> 分别从第一个数组的pos位置和第二个元素的startIndex位置开始，提取count个元素进行比较

**参数：**

| 参数名     | 类型    | 说明                     |
| ---------- | ------- | ------------------------ |
| lh         | Array   | 待比较的第一个数组       |
| pos        | Integer | 第一个数组的开始比较位置 |
| rh         | Array   | 待比较的第二个数组       |
| startIndex | Integer | 第二个数组的开始比较位置 |
| count      | Integer | 参与比较的元素个数       |

**返回值：**

| 类型    | 说明                                                         |
| ------- | ------------------------------------------------------------ |
| Integer | 0表示两个数组完全相等 1表示第一个第一个数组元素大于第二个数组元素 -1表示第一个数组元素小于第二个数组元素 |

**示例：**

```cpp
Vars
    Array<Numeric> cmpArray_1;
    Array<Numeric> cmpArray_2;
Events
    OnInit()
    {
        cmpArray_1 = [0,1,2,3,4,5,6,7,8,9];
        cmpArray_2 = [0,1,1,3,4,5,6,7,8,9,10];
        Integer ret = ArrayCompare(cmpArray_1, 3, cmpArray_2, 3, 3);
        Print("ArrayCompare:" + Text(ret));
        ret = ArrayCompare(cmpArray_1, 2, cmpArray_2, 2, 3);
        Print("ArrayCompare:" + Text(ret));
        ret = ArrayCompare(cmpArray_1, 3, cmpArray_2, 3, 8);
        Print("ArrayCompare:" + Text(ret));
    }
```

**输出：**

> ArrayCompare:0<br>
> ArrayCompare:1<br>
> ArrayCompare:-1
