---
title: "GetTick-获取指定合约的最新的Tick数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=846"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "846"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetTick-获取指定合约的最新的Tick数据

### GetTick-获取指定合约的最新的Tick数据

```cpp
Bool GetTick(String symbol, TickRef tick)
```

**说明：**

> 获取指定合约的最新的Tick数据 ，适用于任何图表周期的数据源，返回最新快照。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String  | 合约代码 |
| tick   | TickRef | 用于存放tick数据 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示获取数据成功或失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Tick val;
        Bool ret = GetTick(Symbol, val);
        Print("GetTick:" + IIFString(ret, "True", "False") + "," + Text(val));
    }
```
