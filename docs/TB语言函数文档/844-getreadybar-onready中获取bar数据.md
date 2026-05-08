---
title: "GetReadyBar-OnReady中获取Bar数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=844"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "844"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetReadyBar-OnReady中获取Bar数据

### GetReadyBar-OnReady中获取Bar数据

```cpp
Bool GetReadyBar(BarRef outbar, Integer Index)
```

**说明：**

> OnReady中获取Bar数据。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| outbar | BarRef  | bar数据 |
| Index  | Integer | bar索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示获取数据成功或失败 |

**示例：**

```cpp
Vars
    Plot plt;
    String tableName("bar");
    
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
            Bar val;
            Bool ret = GetReadyBar(val, i);
            If(ret)
            {
                plt.table(tableName,"value",val.toString(), i);
            }
            Else
            {
                Print("index:" + Text(i) + ",GetReadyBar:False");
            }
        }
    }
```
