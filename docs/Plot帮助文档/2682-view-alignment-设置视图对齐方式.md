---
title: "\"view-alignment\"-设置视图对齐方式"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2682"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2682"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "view-alignment"-设置视图对齐方式

### 4.32 "view-alignment"-设置视图对齐方式

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名 "view-alignment"

| 参数  | 类型    | 说明             |
| ----- | ------- | ---------------- |
| value | String | 对齐方式,支持bottomleft，bottomright，topleft，topright |

- 示例

~~~CPP
Vars
    //此处添加变量
    Plot plt;
Events
    OnReady()
    {
        plt.setOption("label", "view-alignment", "bottomleft");
        plt.setOption("label", "view-margin-x", "2%"); 
        plt.setOption("label", "view-margin-y", "2%"); 
        plt.text("label", 1, 0, "text1");
    	plt.text("label", 2, 0, "text2");
    }
    
~~~
