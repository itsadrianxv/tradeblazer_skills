---
title: "ArrayInsertRange-一维数组多个数据插入"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=387"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "387"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayInsertRange-一维数组多个数据插入

### ArrayInsertRange-一维数组多个数据插入

```cpp
Integer ArrayInsertRange(ArrayRef arr, Integer pos, ArrayRef src, Integer startIndex, Integer count)
```

**说明：**

> 将src数组的startIndex位置的count个数据插入arr的pos位置

**参数：**

| 参数名     | 类型    | 说明                 |
| ---------- | ------- | -------------------- |
| arr        | Array   | 要插入的数组         |
| pos        | Integer | 插入数据的起始位置   |
| src        | Array   | 插入数据的源数组     |
| startIndex | Integer | 源数组的插入起始位置 |
| count      | Integer | 插入数组元素个个数   |

**返回值：**Integer

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> baseArr = [0,1,2,3,4,5,6,7,8,9];
        Array<Numeric> arr;
        //插入数组多个元素
        ArrayInsertRange(arr, 0, baseArr, 0, GetArraySize(baseArr));
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:10,arr:[0,1,2,3,4,5,6,7,8,9]
