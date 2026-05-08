---
title: "AddStrategyFlag-设置公式标识"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1036"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1036"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AddStrategyFlag-设置公式标识

### AddStrategyFlag-设置公式标识 

```cpp
void AddStrategyFlag(Integer flag, String msg = "")
```

**说明：**

> 设置公式标识。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag   | Integer | <a href="/helper?product_id=999&search=公式标识&type=search" target=_blank>公式标识</a>，如：Enum_Strategy_Finished、Enum_Strategy_Error |
| msg    | String  | 备注信息，默认值为空 |

**返回值：** 无

**示例：**

```cpp
Params
    Numeric FastLength(5);// 短期指数平均线参数
    Numeric SlowLength(20);// 长期指数平均线参数
Vars
    Series<Numeric> AvgValue1; 
    Series<Numeric> AvgValue2;
  
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        AvgValue1 = AverageFC(Close,FastLength);
        AvgValue2 = AverageFC(Close,SlowLength);
        If(AvgValue1[1] > AvgValue2[1] * 1.001)
        {
            if(MarketPosition >= 0)
            {
                Bool ret = Buy(1,Open);
                if(!ret)
                {
                    //设置公式标识
                    AddStrategyFlag(Enum_Strategy_Error);
                    Print("AddStrategyFlag:Enum_Strategy_Error");
                }
            }
        }
        
        If(1.001 * AvgValue1[1] < AvgValue2[1])
        {
            if(MarketPosition <= 0)
            {
                Bool ret = SellShort(1,Open);
                if(!ret)
                {
                    //设置公式标识
                    AddStrategyFlag(Enum_Strategy_Error);
                    Print("AddStrategyFlag:Enum_Strategy_Error");
                }
            }
        }
        Print("CurrentContracts:" + Text(CurrentContracts));
        if(CurrentContracts > 10 || CurrentContracts < -10)
        {
            //设置公式标识
            AddStrategyFlag(Enum_Strategy_Finished);
            Print("AddStrategyFlag:Enum_Strategy_Finished");
        }
    }
```
