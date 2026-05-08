---
title: "DataCount-返回当前策略应用图表数据源的总数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=788"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "788"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DataCount-返回当前策略应用图表数据源的总数

### DataCount-返回当前策略应用图表数据源的总数 

```cpp
Integer DataCount()
```

**说明：**

> 返回当前策略应用图表数据源的总数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer |返回数据源的总数 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("DataCount:" + Text(DataCount()));
    }
```
