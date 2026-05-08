---
title: "ArrayInsert-二维数组元素插入"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=409"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "409"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayInsert-二维数组元素插入

### ArrayInsert-二维数组元素插入

```cpp
void ArrayInsert(ArrayRef<Array<...>> arr, Integer row, Integer column, Bool val)
void ArrayInsert(ArrayRef<Array<...>> arr, Integer row, Integer column, Integer val)
void ArrayInsert(ArrayRef<Array<...>> arr, Integer row, Integer column, Numeric val)
void ArrayInsert(ArrayRef<Array<...>> arr, Integer row, Integer column, String val)
```

**说明：**

> 二维数组插入单个元素。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef<Array<...>>          | 需要插入元素的二维数组 |
| row    | Integer                       | 需要插入元素的二维数组的起始行 |
| column | Integer                       | 需要插入元素的二维数组的起始列 |
| val    | Bool、Integer、Numeric、String | 插入的数据 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr;
        Integer i;
        Integer count = 0;
        For i = 0 To 2
        {
            Integer j;
            For j = 0 To 3
            {
                ArrayInsert(arr, i, j, count);//二维数组插入单个元素
                count = count + 1;
            }
        }
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:3,arr:[[0,1,2,3],[4,5,6,7],[8,9,10,11]]
