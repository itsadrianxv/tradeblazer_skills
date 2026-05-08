---
title: "Q_Status-当前策略应用商品的行情状态标识"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=684"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "684"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_Status-当前策略应用商品的行情状态标识

### Q_Status-当前策略应用商品的行情状态标识

```cpp
Integer Q_Status()
```

**说明：**

> 当前策略应用商品的行情状态标识。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。<br>
> v1.3.1.6版本新增。

**参数：**

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | <a href="/helper?product_id=999&search=Q行情状态标识&type=search" target=_blank>Q行情状态标识</a> |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Q_Status:" + Text(Q_Status()));
    }
```
