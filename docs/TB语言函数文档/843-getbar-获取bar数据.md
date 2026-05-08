---
title: "GetBar-获取bar数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=843"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "843"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetBar-获取bar数据

### GetBar-获取bar数据

```cpp
Bool GetBar(BarRef outbar,Integer lBack = 0)
```

**说明：**

> 获取bar数据。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| outbar | BarRef  | bar数据 |
| lBack  | Integer | 当前Bar向前回溯的Bar数，默认值为当前Bar |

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
         plt.setOption(tableName,"column-index","datetime=0");
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        Bar val;
        Bool ret = GetBar(val, 0);
        String strTime = DateTimeToString(D + T);
        plt.table(tableName,"value0",val.toString(), strTime);
        ret = GetBar(val, 1);
        plt.table(tableName,"value1",val.toString(), strTime);
    }
```

<a href="/helper?product_id=999&search=[ 案例： bar数据获取和写入 ]&type=search" target=_blank>[ 案例： bar数据获取和写入 ]</a>
