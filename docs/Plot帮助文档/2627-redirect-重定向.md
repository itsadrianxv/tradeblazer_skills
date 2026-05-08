---
title: "redirect-重定向"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2627"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2627"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# redirect-重定向

### 2.2 redirect-重定向

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

-  plot对象所画的数据重定向到指定组件

~~~cpp
redirect(String component,String name);
~~~

-  参数			

| 参数|类型|说明|
| ------- | ------ | ------|
| component |String |组件名称，目前只支持table可以重定向'量化看盘' |
| name |String |组件实例名称 |

~~~cpp
plt.redirect('量化看盘');
~~~
