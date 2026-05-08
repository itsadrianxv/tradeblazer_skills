---
title: "ArrayClear-一维数组元素清空"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=392"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "392"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayClear-一维数组元素清空

### ArrayClear-一维数组元素清空

```cpp
void ArrayClear(ArrayRef arr)
```

**说明：**

> 将给定的数组中所有的元素进行清空

**参数：**

| 参数名 | 类型  | 说明                 |
| ------ | ----- | -------------------- |
| arr    | Array | 待清空所有元素的数组 |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Numeric> arr;
Events
    OnInit()
    {
        arr = [1,2,3,4,5];
        ArrayClear(arr);
        Integer size = GetArraySize(arr);
        Print("arr=" + TextArray(arr) + ",size=" + Text(size));
    }
```

**输出:**

> arr=[],size=0
