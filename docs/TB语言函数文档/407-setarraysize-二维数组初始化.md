---
title: "SetArraySize-二维数组初始化"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=407"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "407"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetArraySize-二维数组初始化

### SetArraySize-二维数组初始化

```cpp
void SetArraySize(ArrayRef<Array<...>> arr, Integer row, Integer column, Bool defaultValue)
void SetArraySize(ArrayRef<Array<...>> arr, Integer row, Integer column, Integer defaultValue)
void SetArraySize(ArrayRef<Array<...>> arr, Integer row, Integer column, Numeric defaultValue)
void SetArraySize(ArrayRef<Array<...>> arr, Integer row, Integer column, String defaultValue)
```

**说明：**

> 设置二维数组的大小和初始值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr          | ArrayRef<Array<...>>          | 需要设置初始大小和默认值的二维数组 |
| row          | Integer                       | 设置二维数组初始的行大小 |
| column       | Integer                       | 设置二维数组初始的列大小 |
| defaultValue | Bool、Integer、Numeric、String | 二维数组的初始值 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr;
        SetArraySize(arr, 2, 3, 1.2);//设置数组大小和初始值
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:2,arr:[[1.2,1.2,1.2],[1.2,1.2,1.2]]
