---
title: "SetKlineLayout-设置k线布局位置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1154"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1154"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetKlineLayout-设置k线布局位置

### SetKlineLayout-设置k线布局位置 

```cpp
void SetKlineLayout(Integer row, Integer column)
```

**说明：**

> 设置k线布局位置。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| row    | Integer | 行号 |
| column | Integer | 列号 |

**返回值：**无

**示例：**

```cpp
Events
    OnReady()
    {
      SetKlineLayout(0, 1);
    }
```
