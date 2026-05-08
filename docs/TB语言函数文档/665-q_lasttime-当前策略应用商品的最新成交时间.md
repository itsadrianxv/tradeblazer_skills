---
title: "Q_LastTime-当前策略应用商品的最新成交时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=665"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "665"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_LastTime-当前策略应用商品的最新成交时间

### Q_LastTime-当前策略应用商品的最新成交时间

```cpp
TimeStamp Q_LastTime()
```

**说明：**

> 当前策略应用商品的最新成交时间，返回值为Time类型。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。<br>
> v1.3.3.0版本修改。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 最新成交<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Print("Q_LastTime:" + Text(Q_LastTime()));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：实时行情展示 ] &type=search" target=_blank>[ 案例：实时行情展示 ] </a>
