---
title: "UnsubscribeTick-取消订阅tick行情"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1075"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1075"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# UnsubscribeTick-取消订阅tick行情

### UnsubscribeTick-取消订阅tick行情

```cpp
Bool UnsubscribeTick(String symbol)
```

**说明：**

> 取消订阅tick行情。<br>
> v1.3.1.6版本新增。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 取消订阅成功返回True，取消订阅失败返回False |

**示例：**

```cpp
Vars
    Integer count(0);

Events
    OnInit()
    {
        Bool ret = SubscribeTick(RelativeSymbol);
        Print("SubscribeTick:" + IIFString(ret, "True", "False"));
    }
    OnBarOpen(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Tick val;
            Bool ret = GetTick(RelativeSymbol, val);
            Print("GetTick:" + IIFString(ret, "True", "False") + "," + Text(val));
            count = count + 1;
            if(count == 10)
            {
                Bool ret = UnsubscribeTick(RelativeSymbol);
                Print("UnsubscribeTick:" + IIFString(ret, "True", "False"));
            }
        }
    }
```
