---
title: "ArrayColumnErase-二维数组指定列删除"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=416"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "416"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayColumnErase-二维数组指定列删除

### ArrayColumnErase-二维数组指定列删除

```cpp
void ArrayColumnErase(ArrayRef<Array<...>> arr, Integer pos, Integer count)
```

**说明：**

> 二维数组删除指定列。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef<Array<...>> | 要删除的数组 |
| pos    | Integer | 删除的起始位置 |
| count  | Integer | 删除的数组元素个数 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        ArrayColumnErase(arr, 0, GetArraySize(arr[0]));//二维数组删除指定列
        Integer size = GetArraySize(arr);
        Print("ArrayColumnErase,size:" + Text(size) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> ArrayColumnErase,size:0,arr:[]
