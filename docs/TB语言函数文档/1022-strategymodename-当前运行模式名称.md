---
title: "StrategyModeName-当前运行模式名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1022"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1022"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StrategyModeName-当前运行模式名称

### StrategyModeName-当前运行模式名称 

```cpp
String StrategyModeName()
```

**说明：**

> 当前运行模式名称。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前运行模式名称 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("StrategyModeName:" + StrategyModeName());
    }
```
