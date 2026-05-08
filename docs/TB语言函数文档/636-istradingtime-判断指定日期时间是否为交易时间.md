---
title: "IsTradingTime-判断指定日期时间是否为交易时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=636"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "636"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsTradingTime-判断指定日期时间是否为交易时间

### IsTradingTime-判断指定日期时间是否为交易时间

```cpp
Bool IsTradingTime(TimeStamp dateTime)
Bool IsTradingTime(String symbol, TimeStamp dateTime)
```

**说明：**

> 判断当前合约或指定合约下指定日期时间是否为交易时间。<br> 
> v1.3.3.0版本修改。 
**注意**datetime必须带时间和分钟，不能是整数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol   | String  | 合约代码 |
| dateTime | TimeStamp | <a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 是交易时间返回True，不是返回False |

**示例：**

```cpp
Vars
    Global Integer id(0);

Events
    OnInit()
    {
         id = SubscribeBar("000001.SZSE", "1d", 20201029, 20210101);
    }

    OnReady()
    {
        Bool ret = data[id].IsTradingTime(20201029.1000);
        Print("IsTradingTime:" + IIFString(ret, "True", "False"));
        ret = IsTradingTime("CL888.NYMEX", 20201029.1030);
        Print("IsTradingTime:" + IIFString(ret, "True", "False"));
    }
```
