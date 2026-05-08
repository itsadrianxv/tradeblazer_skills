---
title: "GetMarginRate-当前策略应用商品的默认保证金比率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1042"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1042"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetMarginRate-当前策略应用商品的默认保证金比率

### GetMarginRate-当前策略应用商品的默认保证金比率 

```cpp
Bool GetMarginRate(MarginRateRef rate)
```

**说明：**

> 当前策略应用商品的默认保证金比率, 在OnInit之后调用，会重新运行公式，信息来自用户策略单元的设置，仅对期货有效。<br>
> v1.3.3.1版本修改。

**参数：** 

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| rate   | MarginRateRef | <a href="/helper?product_id=999&search=保证金率&type=search" target=_blank>保证金率</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        MarginRate rate;
    	//当前策略应用商品的默认保证金比率
    	GetMarginRate(rate);
        Print("GetMarginRate:" + Text(rate));
    }
```
