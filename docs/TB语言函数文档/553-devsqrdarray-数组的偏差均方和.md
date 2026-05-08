---
title: "DevSqrdArray-数组的偏差均方和"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=553"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "553"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DevSqrdArray-数组的偏差均方和

### DevSqrdArray-数组的偏差均方和

```cpp
Numeric DevSqrdArray(ArrayRef<Numeric> arr)
```

**说明：**

> 计算指定数组的偏差均方和。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数组的偏差均方和 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = DevSqrdArray(arr);//求数组的偏差均方和
        Print("DevSqrdArray,value:" + Text(val));
    }
```

**输出：**

> DevSqrdArray,value:82.5
