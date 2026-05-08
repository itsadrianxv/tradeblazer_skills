---
title: "ArrayErase-二维数组行删除"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=415"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "415"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayErase-二维数组行删除

### ArrayErase-二维数组行删除

```cpp
void ArrayErase(ArrayRef<Array<...>> arr, Integer pos, Integer count)
```

**说明：**

> 二维数组删除行。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef<Array<...>> | 要删除的二维数组 |
| pos    | Integer | 要删除的二维数组的起始行下标索引 |
| count  | Integer | 要删除的行个数 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        ArrayErase(arr, 0, GetArraySize(arr));//二维数组删除行
        Integer size = GetArraySize(arr);
        Print("ArrayErase,size:" + Text(size) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> ArrayErase,size:0,arr:[]
