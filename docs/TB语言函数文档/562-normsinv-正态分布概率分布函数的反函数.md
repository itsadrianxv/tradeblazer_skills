---
title: "Normsinv-正态分布概率分布函数的反函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=562"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "562"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Normsinv-正态分布概率分布函数的反函数

### Normsinv-正态分布概率分布函数的反函数

```cpp
Numeric Normsinv(Numeric p = 0.1)
```

**说明：**

> 正态分布概率分布函数的反函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| p      | Numeric | 概率 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 正态分布概率分布函数的反函数值 |

**示例：**

```cpp
Events
    OnInit()
    {
        //正态分布概率分布函数的反函数
        Print("Normsinv:" + Text(Normsinv(0.382031)));
    }
```

**输出：**

> Normsinv:-0.300151
