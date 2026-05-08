---
title: "GetTick-获取Tick周期数据源的Tick数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=845"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "845"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetTick-获取Tick周期数据源的Tick数据

### GetTick-获取Tick周期数据源的Tick数据

```cpp
Bool GetTick(TickRef tick, Integer lBack = 0)
```

**说明：**

> 获取Tick周期数据源的Tick数据，仅适用于TICK周期的行情。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| tick   | TickRef | 用于存放tick数据的变量 |
| lBack  | Integer | 当前Bar向前回溯的Bar数，默认值为当前Bar |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示获取数据成功或失败 |

**示例：**

```cpp
Vars
    Plot plt;
    String tableName("tick");
    
Events
    OnInit()
    {
         plt.setOption(tableName,"data-pagination",False);
         plt.setOption(tableName,"column-index","datetime=0");
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        Tick val;
        Bool ret = GetTick(val, 0);
        String strTime = DateTimeToString(D + T);
        plt.table(tableName,"value0",val.toString(), strTime);
        ret = GetTick(val, 1);
        plt.table(tableName,"value1",val.toString(), strTime);
    }
```
