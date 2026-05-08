---
title: "SetArraySize-一维数组大小和初始值设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=384"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "384"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetArraySize-一维数组大小和初始值设置

### SetArraySize-一维数组大小和初始值设置

```cpp
void SetArraySize(ArrayRef arr, Integer count, Bool defaultValue)
void SetArraySize(ArrayRef arr, Integer count, Integer defaultValue)
void SetArraySize(ArrayRef arr, Integer count, Numeric defaultValue)
void SetArraySize(ArrayRef arr, Integer count, String defaultValue)
```

**说明：**

> 设置给定数组的初始大小并用给定的默认值进行填充

**参数：**

| 参数名       | 类型                           | 说明                       |
| ------------ | ------------------------------ | -------------------------|
| arr          | Array                          | 需要设置大小和初始值的数组 |
| count        | Integer                        | 数组初始化的大小           |
| defaultValue | Bool、Integer、Numeric、String | 数组的初始值               |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr;
        SetArraySize(arr, 5, 1.2);//设置数组大小和初始值
        Print(TextArray(arr));
    }
```

**输出：**

> [1.2,1.2,1.2,1.2,1.2]
