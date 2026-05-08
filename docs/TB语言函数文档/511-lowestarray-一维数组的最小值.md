---
title: "LowestArray-一维数组的最小值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=511"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "511"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LowestArray-一维数组的最小值

### LowestArray-一维数组的最小值

```cpp
Numeric LowestArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组的最小值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求最小值的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的最小值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,3,5,7,9,8,6,4,2,0];
        Numeric val = LowestArray(arr);//求数组的最小值
        Print("LowestArray,value:" + Text(val));
    }
```

**输出：**

> LowestArray,value:0
