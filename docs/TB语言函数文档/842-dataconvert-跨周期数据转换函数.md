---
title: "DataConvert-跨周期数据转换函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=842"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "842"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DataConvert-跨周期数据转换函数

### DataConvert-跨周期数据转换函数 

```cpp
Numeric DataConvert(Numeric Price,String strPeriodType,Numeric nPeriodNums,String strDataType)
```

**说明：**

> 该函数为跨周期数据转换函数，可通过小周期生成大周期数据。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price         | Numeric | 用于进行转换的值 |
| strPeriodType | String  | 转换的目标类型，共有四种类型："min","day","week","month" |
| nPeriodNums   | Numeric | 转换的目标周期值，比如5分钟，3天，2周 |
| strDataType   | String  | 数据转换的类型，共有6种方式："open","high","low","close","vol","openint" |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 周期转换后的值 |

**示例：**

```cpp
Vars
    Plot plt;
    String tableName("Bar数据转换");
    
Events
    OnInit()
    {
         plt.setOption(tableName,"data-pagination",False);
         plt.setOption(tableName,"column-index","BarTime=0");
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        String strTime = DateTimeToString(D + T);
        plt.table(tableName,Frequency + "High",High, strTime);
        //跨周期数据转换函数
        plt.table(tableName,"5minHigh",DataConvert(High, "min", 5, "high"), strTime);
        plt.table(tableName,"1dayHigh",DataConvert(High, "day", 1, "high"), strTime);
    }
```
