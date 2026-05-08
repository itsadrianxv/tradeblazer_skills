---
title: "NormalDensityArray-数组的正态分布概率密度"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=563"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "563"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NormalDensityArray-数组的正态分布概率密度

### NormalDensityArray-数组的正态分布概率密度

```cpp
Numeric NormalDensityArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算数组的正态分布概率密度，数据无效时返回-1。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求正态分布概率密度的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的正态分布概率密度 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = NormalDensityArray(arr);//求数组的正态分布概率密度
        Print("NormalDensityArray,value:" + Text(val));
        arr = [18,47,18,31,27,29,28,30,29,31];
        val = NormalDensityArray(arr);//求数组的正态分布概率密度
        Print("NormalDensityArray,value:" + Text(val));
        arr = [18,47,18,31,27,29,28,30,29,31,28,29,30,31,30,29];
        val = NormalDensityArray(arr);//求数组的正态分布概率密度
        Print("NormalDensityArray,value:" + Text(val));
    }
```

**输出：**

> NormalDensityArray,value:0.043662<br>
> NormalDensityArray,value:0.020099<br>
> NormalDensityArray,value:0.013351
