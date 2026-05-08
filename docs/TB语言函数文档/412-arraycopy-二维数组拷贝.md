---
title: "ArrayCopy-二维数组拷贝"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=412"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "412"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayCopy-二维数组拷贝

### ArrayCopy-二维数组拷贝

```cpp
void ArrayCopy(ArrayRef<Array<...>> src, ArrayRef<Array<...>> dst)
```

**说明：**

> 复制二维数组内容。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| src    | ArrayRef<Array<...>> | 复制的源二维数组 |
| dst    | ArrayRef<Array<...>> | 复制的目的二维数组 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> baseArr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        Array<Array<Numeric>> arr;
        ArrayCopy(baseArr, arr);//复制二维数组内容
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:5,arr:[[1,2],[3,4],[5,6],[7,8],[9,10]]
