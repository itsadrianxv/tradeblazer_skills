---
title: "创建/销毁Timer"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言基础&content_id=2782"
product_id: "991"
keyword: "TB语言基础"
content_id: "2782"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# 创建/销毁Timer

### 3.2 创建/销毁Timer

* **函数**：

~~~cpp
//创建定时器
Integer CreateTimer(Integer intervalMillSecs, Numeric beginTime=0,Integer triggerCount=-1);
//销毁定时器
Bool StopTimer(Integer id);
~~~

* **参数**：

| 参数名      | 类型  | 说明|
| -----------| ---- | ------------|
|intervalMillSecs|Integer|时间间隔，单位毫秒|
|begin_time|Numeric|开始时间，默认当前时间|
|triggerCount|Integer|触发次数，默认无限次|

* **返回值类型**：

    id代表定时器的变化，如果id>=0表示成功，否则表示失败

* **语法使用**：

~~~cpp
id = CreateTimer(5*1000);
StopTimer(id);
~~~
