---
title: "NthHigherArray-一维数组的第N大的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=512"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "512"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NthHigherArray-一维数组的第N大的值

### NthHigherArray-一维数组的第N大的值

```cpp
Numeric NthHigherArray(ArrayRef<Numeric> arr, Numeric N) 
```

**说明：**

> 计算指定数组的第N大的值，数据无效时返回-1。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组 |
| N      | Numeric | 要计算第几大的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组的第N大的值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,3,5,7,9,8,6,4,2,0];
        Numeric val = NthHigherArray(arr, 3);//求数组的第N大的值
        Print("NthHigherArray,value:" + Text(val));
    }
```

**输出：**

> NthHigherArray,value:7
