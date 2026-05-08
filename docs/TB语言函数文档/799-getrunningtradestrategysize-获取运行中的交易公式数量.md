---
title: "GetRunningTradeStrategySize-获取运行中的交易公式数量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=799"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "799"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetRunningTradeStrategySize-获取运行中的交易公式数量

### GetRunningTradeStrategySize-获取运行中的交易公式数量 

```cpp
Integer GetRunningTradeStrategySize()
```

**说明：**

> 获取运行中的交易公式数量。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 运行中的交易公式数量 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetRunningTradeStrategySize:" + Text(GetRunningTradeStrategySize()));
    }
```
