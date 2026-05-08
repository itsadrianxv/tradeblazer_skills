---
title: "MarginRatio-当前策略应用商品的默认保证金比率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1061"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1061"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MarginRatio-当前策略应用商品的默认保证金比率

### MarginRatio-当前策略应用商品的默认保证金比率

```cpp
Numeric MarginRatio()
```

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.5.4 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

**说明：**

> 当前公式应用商品的默认保证金比率。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 默认保证金比率 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("MarginRatio:" + Text(MarginRatio()));
    }
```
