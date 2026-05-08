---
title: "ArraySwap-二维数组内容交换"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=413"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "413"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArraySwap-二维数组内容交换

### ArraySwap-二维数组内容交换

```cpp
void ArraySwap(ArrayRef<Array<...>> lh, ArrayRef<Array<...>> rh)
```

**说明：**

> 交换二维数组的内容。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| lh     | ArrayRef<Array<...>> | 进行交换的第一个二维数组 |
| rh     | ArrayRef<Array<...>> | 进行交换的第二个二维数组 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> src = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        Array<Array<Numeric>> dest;
        ArraySwap(src, dest);//交换数组内容
        Integer srcSize = GetArraySize(src);
        Integer destSize = GetArraySize(dest);
        Print("src size:" + Text(srcSize) + "," + TextArray(src));
        Print("dest size:" + Text(destSize) + "," + TextArray(dest));
    }
```

**输出：**

> src size:0,[]<br>
> dest size:5,[[1,2],[3,4],[5,6],[7,8],[9,10]]
