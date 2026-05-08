---
title: "ModeArray-数组的众数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=543"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "543"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ModeArray-数组的众数

### ModeArray-数组的众数

```cpp
Numeric ModeArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组所有元素的众数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求众数的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组所有元素的众数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Array<Numeric> dest;
        Bool ret = ModeArray(arr, dest);//求数组的众数
        Print("ModeArray:" + IIFString(ret,"True","False") + "," + TextArray(dest));
        arr = [1,2,3,4,4,5,5,6,6,7,8,9,10];
        ret = ModeArray(arr, dest);//求数组的众数
        Print("ModeArray:" + IIFString(ret,"True","False") + "," + TextArray(dest));
    }
```

**输出：**

> ModeArray:False,[]<br>
> ModeArray:True,[4,5,6]
