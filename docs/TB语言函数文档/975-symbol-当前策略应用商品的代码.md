---
title: "Symbol-当前策略应用商品的代码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=975"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "975"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Symbol-当前策略应用商品的代码

### Symbol-当前策略应用商品的代码 

```cpp
String Symbol()
```

**说明：**

> 当前策略应用商品的代码，支持bar回溯。<br>
> 例如当前策略插入了ru2001，则Symbol返回字符串“ru2001.SHFE”。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前策略应用商品的代码 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("Symbol:" + Symbol());
    }
```
