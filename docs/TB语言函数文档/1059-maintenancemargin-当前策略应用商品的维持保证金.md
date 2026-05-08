---
title: "MaintenanceMargin-当前策略应用商品的维持保证金"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1059"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1059"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MaintenanceMargin-当前策略应用商品的维持保证金

### MaintenanceMargin-当前策略应用商品的维持保证金

```cpp
Numeric MaintenanceMargin()
```

**说明：**

> 当前策略应用商品的维持保证金（外汇专用）。（暂不支持）

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 初始保证金 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("MaintenanceMargin:" + Text(MaintenanceMargin()));
    }
```
