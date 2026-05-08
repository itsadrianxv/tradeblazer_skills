---
title: "ArraySwap-一维数组内容交换"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=390"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "390"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArraySwap-一维数组内容交换

### ArraySwap-一维数组内容交换

```cpp
void ArraySwap(ArrayRef lh, ArrayRef rh)
```

**说明：**

> 将指定的lh一维数组的所有元素与指定的rh一维数组进行交换

**参数：**

| 参数名 | 类型  | 说明                       |
| ------ | ----- | -------------------------- |
| lh     | Array | 待交换内容的一维数组       |
| rh     | Array | 另一个待交换内容的一维数组 |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Numeric> leftArray;
    Array<Numeric> rightArray;
Events
     OnInit()
     {
         leftArray=[1,2,3];
         rightArray=[11,12,13,14,15];
        ArraySwap(leftArray,rightArray);
        Integer size = GetArraySize(leftArray);
        Print("leftArray=" + TextArray(leftArray) + ",size=" + Text(size));
        size = GetArraySize(rightArray);
        Print("rightArray=" + TextArray(rightArray) + ",size=" + Text(size));
     }
```

**输出：**

> leftArray=[11,12,13,14,15],size=5<br>
> rightArray=[1,2,3],size=3
