---
title: "NthExtremesArray-一维数组的第N个极值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=515"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "515"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NthExtremesArray-一维数组的第N个极值

### NthExtremesArray-一维数组的第N个极值

```cpp
Numeric NthExtremesArray(ArrayRef<Numeric> arr, Numeric N, Bool bMax, NumericRef NthExtremeIndex)
```

**说明：**

> 计算指定数组的第N个极值。<br>
> 返回值为极值的数值，另外通过引用参数ExtremeIndex返回极值在数组中的索引。<br>
> 数据无效时返回-1。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求极值的数值型数组 |
| N      | Numeric | 要计算第几个极值 |
| bMax   | Bool | 求最大值还是最小值，为True表示最大值 |
| NthExtremeIndex | NumericRef | 返回第N极值在数组的索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 第N个极值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,3,5,7,9,8,6,4,2,0];
        Numeric index;
        Numeric val = NthExtremesArray(arr, 3, True, index);//N极值
        Print("NthExtremesArray max,value:" + Text(val) + ",index:" + Text(index));
        val = NthExtremesArray(arr, 3, False, index);//N极值
        Print("NthExtremesArray min,value:" + Text(val) + ",index:" + Text(index));
    }
```

**输出：**

> NthExtremesArray max,value:7,index:3<br>
> NthExtremesArray min,value:2,index:8
