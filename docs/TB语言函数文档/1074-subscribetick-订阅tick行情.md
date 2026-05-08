---
title: "SubscribeTick-订阅tick行情"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1074"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1074"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SubscribeTick-订阅tick行情

### SubscribeTick-订阅tick行情

```cpp
Bool SubscribeTick(String symbol)
```

**说明：**

> 订阅tick行情，不会新增图层，可以通过GetTick获取行情快照。<br>
> 该函数可用来获取非当前数据源的最新行情快照，若不订阅，获取的是过期行情。<br>
> v1.3.1.6版本新增。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 订阅成功返回True，订阅失败返回False  |

**示例：**

```cpp
Events
    OnInit()
    {
        Tick val;
        Bool ret = GetTick(RelativeSymbol, val);
        Print("GetTick:" + IIFString(ret, "True", "False") + "," + Text(val));
        ret = SubscribeTick(RelativeSymbol);
        Print("SubscribeTick:" + IIFString(ret, "True", "False"));
    }
    OnBarOpen(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Tick val;
            Bool ret = GetTick(RelativeSymbol, val);
            Print("GetTick:" + IIFString(ret, "True", "False") + "," + Text(val));
        }
    }
```
