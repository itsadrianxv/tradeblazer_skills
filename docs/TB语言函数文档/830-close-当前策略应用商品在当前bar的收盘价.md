---
title: "Close-当前策略应用商品在当前Bar的收盘价"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=830"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "830"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Close-当前策略应用商品在当前Bar的收盘价

### Close-当前策略应用商品在当前Bar的收盘价 

```cpp
Numeric Close()
```

**说明：**

> 当前策略应用商品在当前Bar的收盘价，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前Bar的收盘价 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Close:" + Text(Close()));
    }
```

<a href="/helper?product_id=999&search=[ 案例： bar数据 ]&type=search" target=_blank>[ 案例： bar数据 ]</a>
