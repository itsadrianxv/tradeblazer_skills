---
title: "Na1Norm2-数组的欧几里得范数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=545"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "545"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1Norm2-数组的欧几里得范数

### Na1Norm2-数组的欧几里得范数

```cpp
Numeric Na1Norm2(ArrayRef<Numeric> a)
```

**说明：**

> 求一维数组的欧几里得范数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef&lt;Numeric&gt; | 原始数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 一维数组的欧几里得范数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = Na1Norm2(arr);//求一维数组的欧几里得范数
        Print("Na1Norm2,value:" + Text(val));
    }
```

**输出：**

> Na1Norm2,value:19.621417
