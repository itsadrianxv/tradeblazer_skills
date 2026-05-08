---
title: "SetInitCapital-设置初始资金，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1039"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1039"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetInitCapital-设置初始资金，仅支持在OnInit中使用

### SetInitCapital-设置初始资金，仅支持在OnInit中使用

```cpp
void SetInitCapital(Numeric initCapital)
```

**说明：**

> 设置初始资金，仅支持在OnInit中使用。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| initCapital | Numeric | 初始资金 |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        //获得投资组合的初始资金
        Print("Portfolio_InitCapital:" + Text(Portfolio_InitCapital()));
        //设置初始资金
        SetInitCapital(5000000);
        //获得投资组合的初始资金
        Print("Portfolio_InitCapital:" + Text(Portfolio_InitCapital()));
    }
```
