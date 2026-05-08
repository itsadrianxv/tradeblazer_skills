---
title: "HighestArray-一维数组的最大值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=510"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "510"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# HighestArray-一维数组的最大值

### HighestArray-一维数组的最大值

```cpp
Numeric HighestArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组的最大值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求最大值的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的最大值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,3,5,7,9,8,6,4,2,0];
        Numeric val = HighestArray(arr);//求数组的最大值 
        Print("HighestArray,value:" + Text(val));
    }
```

**输出：**

> HighestArray,value:9
