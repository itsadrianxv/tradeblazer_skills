---
title: "SummationArray-一维数组的和"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=531"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "531"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SummationArray-一维数组的和

### SummationArray-一维数组的和

```cpp
Numeric SummationArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组所有元素的和。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于求和的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组所有元素的和 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [0,1,2,3,4,5,6,7,8,9];
        Numeric val = SummationArray(arr);//求数组的和
        Print("SummationArray,value:" + Text(val));
    }
```

**输出：**

> SummationArray,value:45
