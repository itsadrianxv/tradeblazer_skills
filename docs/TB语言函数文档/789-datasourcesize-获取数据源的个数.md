---
title: "DataSourceSize-获取数据源的个数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=789"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "789"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DataSourceSize-获取数据源的个数

### DataSourceSize-获取数据源的个数

```cpp
Integer DataSourceSize()
```

**说明：**

> 获取当前策略应用商品数据源的个数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 返回数据源的个数 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("DataSourceSize:" + Text(DataSourceSize()));
    }
```
