---
title: "ArrayInsert-一维数组单个数据插入"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=386"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "386"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayInsert-一维数组单个数据插入

### ArrayInsert-一维数组单个数据插入

```cpp
void ArrayInsert(ArrayRef arr, Integer pos, Bool val)
void ArrayInsert(ArrayRef arr, Integer pos, Integer val)
void ArrayInsert(ArrayRef arr, Integer pos, Numeric val)
void ArrayInsert(ArrayRef arr, Integer pos, String val)
```

**说明：**

> 给定数组的指定位置插入元素信息

**参数：**

| 参数名 | 类型                           | 说明               |
| ------ | ------------------------------ | ------------------ |
| arr    | Array                          | 要插入的数组       |
| pos    | Integer                        | 插入数据的起始位置 |
| val    | Bool、Integer、Numeric、String | 插入的数据值       |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr;
        ArrayInsert(arr, 0, 2);//插入数组单个元素
        ArrayInsert(arr, 1, 3);//插入数组单个元素
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:2,arr:[2,3]
