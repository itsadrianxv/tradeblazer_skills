---
title: "Portfolio_InitCapital-获得投资组合的初始资金"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1040"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1040"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_InitCapital-获得投资组合的初始资金

### Portfolio_InitCapital-获得投资组合的初始资金 

```cpp
Numeric Portfolio_InitCapital()
```

**说明：**

> 获得投资组合的初始资金。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 投资组合的初始资金 |

**示例：**

```cpp
Events
    OnInit()
    {
        //获得投资组合的初始资金
        Print("Portfolio_InitCapital:" + Text(Portfolio_InitCapital()));
    }
```
