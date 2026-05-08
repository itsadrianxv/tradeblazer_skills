---
title: "SetPickConditionDelay-设置选股模式生效延迟Bar，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1020"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1020"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetPickConditionDelay-设置选股模式生效延迟Bar，仅支持在OnInit中使用

### SetPickConditionDelay-设置选股模式生效延迟Bar，仅支持在OnInit中使用

```cpp
void SetPickConditionDelay(Integer delayBar)
```

**说明：**

> 设置选股模式生效延迟Bar，仅支持在OnInit中使用。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| delayBar | Integer | 延迟Bar，delayBar为1表示当前bar往后延迟一根bar |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        //选股延迟1跟bar生效
        SetPickConditionDelay(1);
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            //每个月的第一根bar选股
            if(intPart(Date/100) > intPart(Date[1]/100))
            {
                SetPickCondition();
                Print("SetPickCondition:" + Text(Date));
            }
            //所有含SetPickCondition公式都选中当前bar，IsAllPickCondition才会返回成功
            if(IsAllPickCondition())
            {
                Print("IsAllPickCondition:" + Text(Date));
            }
        }
    }
```
