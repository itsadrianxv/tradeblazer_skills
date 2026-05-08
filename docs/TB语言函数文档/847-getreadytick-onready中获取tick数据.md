---
title: "GetReadyTick-OnReady中获取Tick数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=847"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "847"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetReadyTick-OnReady中获取Tick数据

### GetReadyTick-OnReady中获取Tick数据

```cpp
Bool GetReadyTick(TickRef tick, Integer Index)
```

**说明：**

> OnReady中获取Tick数据。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| tick   | TickRef | tick数据 |
| Index  | Integer | bar索引 |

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
         plt.setOption(tableName,"column-index","index=0");
    }
    
    OnReady()
    {
        Integer i;
        For i = 0 To BarCount - 1
        {
            Tick val;
            Bool ret = GetReadyTick(val, i);
            If(ret)
            {
                plt.table(tableName,"value",val.toString(), i);
            }
            Else
            {
                Print("index:" + Text(i) + ",GetReadyTick:False");
            }
        }
    }
```
