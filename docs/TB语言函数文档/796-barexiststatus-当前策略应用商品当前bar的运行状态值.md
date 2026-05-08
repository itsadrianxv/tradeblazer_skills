---
title: "BarExistStatus-当前策略应用商品当前Bar的运行状态值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=796"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "796"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarExistStatus-当前策略应用商品当前Bar的运行状态值

### BarExistStatus-当前策略应用商品当前Bar的运行状态值 

```cpp
Integer BarExistStatus()
```

**说明：**

> 当前策略应用商品当前Bar的运行状态值，返回值1表示为Bar运行中，返回值为2表示为Bar运行结束。
> 该函数是用来判断图层是否对齐。
> 如果驱动的时候，当前图层的状态和驱动图层的时间不一致，返回2。
> 举个例子，如果现在螺纹和黄金叠加，晚上00: 30分，黄金收到行情数据驱动，返回1，螺纹返回2，因为螺纹已经在23点收盘了。
> 或者当多图层的时候，某个图层收到了新数据驱动产生了一个新bar，而其他图层还没产生新bar，这个新bar图层返回1，其他图层都返回2。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前Bar的运行状态值，1表示为Bar运行中，2表示为Bar运行结束 |

**示例：**

```cpp
Events
    OnInit()
    {
        SubscribeBar("ag888.SHFE", "10s",20210401);
        SubscribeBar("ag2105.SHFE", "10s",20210401);//不活跃的合约
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount-1]
        {
            Integer status = BarExistStatus();
            if(status == 2)
            {
                String strDateTime = DateTimeToString(Date + Time);
                //当前数据源当前bar运行结束时，不支持print打印数据，可以在别的数据源上打印当前数据
                Data[0].Print("DateTime:" + strDateTime);
                Data[0].Print("BarExistStatus:" + Text(status));
            }
        }
    }
```
