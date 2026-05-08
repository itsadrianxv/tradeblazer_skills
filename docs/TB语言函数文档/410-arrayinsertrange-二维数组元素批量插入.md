---
title: "ArrayInsertRange-二维数组元素批量插入"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=410"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "410"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayInsertRange-二维数组元素批量插入

### ArrayInsertRange-二维数组元素批量插入

```cpp
Integer ArrayInsertRange(ArrayRef<Array<...>> arr, Integer row, Integer column, ArrayRef<Array<...>> src, Integer startRow, Integer startColumn, Integer count)
```

**说明：**

> 二维数组插入多个元素。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr         | ArrayRef<Array<...>> | 需要插入元素的二维数组 |
| row         | Integer              | 需要插入元素的二维数组的起始行 |
| column      | Integer              | 需要插入元素的二维数组的起始列 |
| src         | ArrayRef<Array<...>> | 插入数据的源数组 |
| startRow    | Integer              | 源数组的插入的起始行 |
| startColumn | Integer              | 源数组的插入的起始列 |
| count       | Integer              | 需要插入的数组元素的个数 |

**返回值：**Integer

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> baseArr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        Array<Array<Numeric>> arr;
        Integer i;
        For i = 0 To GetArraySize(baseArr) - 1
        {
            //二维数组插入多个元素
            Integer size = GetArraySize(baseArr[i]);
            ArrayInsertRange(arr, i, 0, baseArr, i, 0, size);
        }
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:5,arr:[[1,2],[3,4],[5,6],[7,8],[9,10]]
