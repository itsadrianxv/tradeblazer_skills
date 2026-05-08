---
title: "SetQuoteBackBarSize-设置最大的可供回溯访问的数据样本大小"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1064"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1064"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetQuoteBackBarSize-设置最大的可供回溯访问的数据样本大小

### SetQuoteBackBarSize-设置最大的可供回溯访问的数据样本大小

```cpp
void SetQuoteBackBarSize(Integer size)
```

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.5.4 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

**说明：**

> 设置最大的可供回溯访问的数据样本大小,设置0或负数表示不限制,仅支持在OnInit中设置。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| size | Integer | 最大的可供回溯大小 |

**返回值：**无

**示例：**

```cpp
Events
	OnInit()
    {
        SetQuoteBackBarSize(100);
    }
```
