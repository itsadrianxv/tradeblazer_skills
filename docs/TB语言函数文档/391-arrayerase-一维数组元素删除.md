---
title: "ArrayErase-一维数组元素删除"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=391"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "391"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayErase-一维数组元素删除

### ArrayErase-一维数组元素删除

```cpp
void ArrayErase(ArrayRef arr, Integer pos, Integer count)
```

**说明：**

> 将数组中从位置pos开始的count个元素删除

**参数：**

| 参数名 | 类型    | 说明               |
| ------ | ------- | ---------------- |
| arr    | Array   | 待删除元素的数组   |
| pos    | Integer | 删除元素的起始位置 |
| count  | Integer | 删除元素的个数     |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Numeric> arr;
Events
    OnInit()
    {
        arr=[1,2,3,4,5,6];
        ArrayErase(arr,1,3);
        Integer size = GetArraySize(arr);
        Print("arr=" + TextArray(arr) + ",size=" + Text(size));
    }
```

**输出：**

> arr=[1,5,6],size=3
