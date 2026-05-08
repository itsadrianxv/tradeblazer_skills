---
title: "SetBeginBarMaxCount-设置最大起始bar数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1033"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1033"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetBeginBarMaxCount-设置最大起始bar数

### SetBeginBarMaxCount-设置最大起始bar数 

```cpp
void SetBeginBarMaxCount(Integer count)
```

**说明：**

> 设置最大起始bar数，在oninit域设置。<br>
> 值为0，表示设置无效。<br>
> 一般使用场景：<br>
> 多图层叠加时，由于图层数据的开始时间不相同，图表会强制所有图层，按照最晚开始时间的品种的开始时间为统一，绘制图形。<br>
> 例如，叠加10个数据源，9个数据源开始时间为2015年1月1日，1个数据源为2016年1月1日，那么所有数据源统一从2016年1月1日开始绘制交易信号。<br>
> 在测试报告中，虽然样本区间有2015年，但是由于整个2015年间没有绘制交易信号，所以净值不会发生改变。如果需要让每个品种都按照自己的起始时间绘制交易信号，可以使用该函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| count  | Integer | 最大起始bar数 |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        //设置最大起始bar数
        SetBeginBarMaxCount(10);
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        Buy(1,Open);
    }
```
