---
title: "SetCommissionRate-设置手续费率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1043"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1043"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetCommissionRate-设置手续费率

### SetCommissionRate-设置手续费率 

```cpp
Bool SetCommissionRate(CommissionRateRef rate)
Bool SetCommissionRate(Integer flag, Numeric rate）  兼容代码，不推荐使用
```
**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.3.1 | 修改 ||
| TBQuantV1.3.5.4 | 添加 | 添加SetCommissionRate(Integer flag, Numeric rate )重载|
| 智大领峰V1.0.0.0 | 添加 | 添加SetCommissionRate(Integer flag, Numeric rate )重载|

**说明：**

> 设置手续费率, 在OnInit之后调用，会重新运行公式。<br>

**参数：**
```cpp
Bool SetCommissionRate(CommissionRateRef rate)
```
| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| rate   | CommissionRateRef | <a href="/helper?product_id=999&search=手续费率&type=search" target=_blank>手续费率</a> |

```cpp
Bool SetCommissionRate(Integer flag, Numeric rate )
```
| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag   | Integer | <a href="/helper?product_id=999&search=费率类型&type=search" target=_blank>费率类型</a> |
| rate   | Numeric | 手续费率 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 设置成功返回True，设置失败返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        CommissionRate rate;
        //当前策略应用商品的默认手续费率
        GetCommissionRate(rate);
        Print("GetCommissionRate:" + Text(rate));
        //设置手续费率
        CommissionRate newRate;
        newRate.ratioType = Enum_Rate_PointPerHand;
        newRate.openRatio = 2;
        newRate.closeRatio = 3;
        newRate.closeTodayRatio = 5;
        Bool ret = SetCommissionRate(newRate);
        Print("SetCommissionRate" + IIFString(ret, "True", "False"));
        //当前策略应用商品的默认手续费率
        GetCommissionRate(rate);
        Print("GetCommissionRate:" + Text(rate));
    }
```
