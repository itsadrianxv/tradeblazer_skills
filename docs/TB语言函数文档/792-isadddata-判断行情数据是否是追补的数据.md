---
title: "IsAddData-判断行情数据是否是追补的数据"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=792"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "792"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsAddData-判断行情数据是否是追补的数据

### IsAddData-判断行情数据是否是追补的数据  

```cpp
Bool IsAddData(Integer i, Integer offset = 10)
```

**说明：**

> 判断行情数据是否是追补的数据，该函数已废弃。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| i      | Integer | 第几个品种 |
| offset | Integer | 品种的K线回溯BAR数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 是补的数据返回TRUE，否则返回FALSE |
