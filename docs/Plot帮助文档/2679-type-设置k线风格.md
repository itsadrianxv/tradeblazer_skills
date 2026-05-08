---
title: "\"type\"-设置K线风格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2679"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2679"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "type"-设置K线风格

### 4.29 "type"-设置K线风格

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | 不支持 ||

- 属性名 "type"

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| 0 | Integer | 蜡烛图 |
| 1 | Integer | 中空蜡烛图 |
| 2 | Integer | 美国线 |
| 3 | Integer | 宝塔图 |
| 4 | Integer | 收盘价 |
| 5 | Integer | 面积图 |

- 示例

~~~CPP

Vars
    //此处添加变量
    Plot plt;
Events
    Oninit()
    {
		//设置为宝塔图
        plt.setOption("kLine","type",3);
        plt.figure();
    }
    onBar(ArrayRef<Integer> indexs)
    { 
        Bar br;
        GetBar(br);
        plt.kline("kLine",br);
    }
~~~
