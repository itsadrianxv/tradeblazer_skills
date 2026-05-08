---
title: "BarCount-当前策略应用商品数据的Bar总数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=793"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "793"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarCount-当前策略应用商品数据的Bar总数

### 20.6 BarCount-当前策略应用商品数据的Bar总数 

```
Integer BarCount()
```

**说明：**

> 当前策略应用商品数据的Bar总数,不建议跨周期使用

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前数据源的Bar总数 |

**示例：**

```
Events
    OnReady()
    {
        Print("BarCount:" + Text(BarCount));
    }
```
