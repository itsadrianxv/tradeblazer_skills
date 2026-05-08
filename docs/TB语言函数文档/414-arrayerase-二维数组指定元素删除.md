---
title: "ArrayErase-二维数组指定元素删除"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=414"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "414"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayErase-二维数组指定元素删除

### ArrayErase-二维数组指定元素删除

```cpp
void ArrayErase(ArrayRef<Array<...>> arr, Integer row, Integer column, Integer count)
```

**说明：**

> 二维数组的指定元素删除。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef<Array<...>> | 要删除的二维数组 |
| row    | Integer | 要删除的二维数组的起始行 |
| column | Integer | 要删除的二维数组的起始列 |
| count  | Integer | 要删除的元素个数 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        Integer i;
        For i = 0 To GetArraySize(arr) - 1
        {
            ArrayErase(arr, i, 0, GetArraySize(arr[i]));//删除数组指定元素
        }
        Integer size = GetArraySize(arr);
        Print("ArrayErase,size:" + Text(size) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> ArrayErase,size:5,arr:[[0,0],[0,0],[0,0],[0,0],[0,0]]
