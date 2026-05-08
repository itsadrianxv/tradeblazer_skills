---
title: "StrategyMode-当前运行模式"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1021"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1021"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StrategyMode-当前运行模式

### StrategyMode-当前运行模式 

```cpp
Integer StrategyMode()
```

**说明：**

> 当前运行模式。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前<a href="/helper?product_id=999&search=运行模式&type=search" target=_blank>运行模式</a>，如：Enum_Mode_Strategy_Trade、Enum_Mode_Strategy_Chart、Enum_Mode_Strategy_Radar、Enum_Mode_Strategy_Pattern、Enum_Mode_Strategy_Optimize |

**示例：**

```cpp
Events
    OnInit()
    {
        //当前运行模式
        Integer mode = StrategyMode();
        Print("StrategyMode:" + Text(mode));
        if(mode == Enum_Mode_Strategy_Chart)
        {
            SetInitCapital(2000000);
        }
        if(mode == Enum_Mode_Strategy_Trade)
        {
            SetInitCapital(5000000);
        }
    }
```
