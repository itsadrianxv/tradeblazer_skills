---
title: "ExtremesArray-一维数组的极值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=514"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "514"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ExtremesArray-一维数组的极值

### ExtremesArray-一维数组的极值

```cpp
Numeric ExtremesArray(ArrayRef<Numeric> arr, Bool bMax, NumericRef ExtremeIndex) 
```

**说明：**

> 计算数值型数组中的极值;<br>
> 返回值为极值的数值，另外通过引用参数ExtremeIndex返回极值在数组中的索引。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求极值的数值型数组 |
| bMax   | Bool | 求最大值还是最小值，为True表示最大值 |
| ExtremeIndex | NumericRef | 返回极值在数组的索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组中的极值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,3,5,7,9,8,6,4,2,0];
        Numeric index;
        Numeric val = ExtremesArray(arr, True, index);//求数组的极值
        Print("ExtremesArray max,value:" + Text(val) + ",index:" + Text(index));
        val = ExtremesArray(arr, False, index);//求数组的极值
        Print("ExtremesArray min,value:" + Text(val) + ",index:" + Text(index));
    }
```

**输出：**

> ExtremesArray max,value:9,index:4<br>
> ExtremesArray min,value:0,index:9
