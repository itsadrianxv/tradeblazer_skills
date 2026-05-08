---
title: "Volatility-历史波动率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1098"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1098"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Volatility-历史波动率

### Volatility-历史波动率 

```cpp
Numeric Volatility(Series<Numeric> initdata, Numeric daylength)
```

**说明：**

> 返回标的物的历史波动率。正常情况下计算历史波动率，如果数据不足等无法计算则返回历史波动率的默认值10。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| initdata | Series&lt;Numeric&gt; | 价格序列 |
| daylength | Numeric | 标准差的周期 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 标的物的历史波动率 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataSourceSize() - 1]
        {
            Print("Volatility:" + Text(Volatility(Close,30)));
        }
    }
```
