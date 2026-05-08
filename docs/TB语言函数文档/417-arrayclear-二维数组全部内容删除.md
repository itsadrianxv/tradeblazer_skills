---
title: "ArrayClear-二维数组全部内容删除"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=417"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "417"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayClear-二维数组全部内容删除

### ArrayClear-二维数组全部内容删除

```cpp
void ArrayClear(ArrayRef<Array<...>> arr)
```

**说明：**

> 删除二维数组的全部内容。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef<Array<...>> | 需要删除全部内容的二维数组 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        ArrayClear(arr);//删除二维数组的全部内容
        Integer size = GetArraySize(arr);
        Print("ArrayClear,size:" + Text(size) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> ArrayClear,size:0,arr:[]
