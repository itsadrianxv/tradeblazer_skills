---
title: "SetMarginRate-设置保证金率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1041"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1041"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetMarginRate-设置保证金率

### SetMarginRate-设置保证金率 

```cpp
Bool SetMarginRate(MarginRateRef rate)
Bool SetMarginRate(Numeric rate) //兼容代码，不推荐使用
```

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.3.1 | 修改 ||
| TBQuantV1.3.5.4 | 添加 | 添加SetMarginRate(Numeric rate)重载函数 |
| 智大领峰V1.0.0.0 | 添加 | 添加SetMarginRate(Numeric rate)重载函数 |

**说明：**

> 设置保证金率, 在OnInit之后调用，会重新运行公式。<br>

**参数：**

```cpp
Bool SetMarginRate(MarginRateRef rate)
```

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| rate   | MarginRateRef | <a href="/helper?product_id=999&search=保证金率&type=search" target=_blank>保证金率</a> |

```cpp
Bool SetMarginRate(Numeric rate)
```

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| rate   | Numeric | 保证金费率 |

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
        //设置保证金率
        MarginRate newRate;
        newRate.ratioType = Enum_Rate_PointPerHand;
        newRate.longMarginRatio = 2;
        newRate.shortMarginRatio = 3;
        Bool ret = SetMarginRate(newRate);
        Print("SetMarginRate:" + IIFString(ret, "True", "False"));
        //当前策略应用商品的默认保证金比率
        GetMarginRate(rate);
        Print("GetMarginRate:" + Text(rate));
    }
```

```cpp
Events
    OnInit()
    {
    	//设置保证金率为10%
        Bool ret = SetMarginRate(0.1); 
        Print("SetMarginRate:" + IIFString(ret, "True", "False"));
        //当前策略应用商品的默认保证金比率
        MarginRate rate;
        GetMarginRate(rate);
        Print("GetMarginRate:" + Text(rate));
    }
```
