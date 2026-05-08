---
title: "setOption-设置属性函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2651"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2651"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# setOption-设置属性函数

### 4.1 setOption-设置属性函数

- setOption(name,option, value)函数设置对象属性

~~~cpp
plt.setOption(name,option,value);
~~~

-  参数

| 参数   | 类型   | 说明                                             |
| ------ | ------ | -----------------------------------------------|
| name   | String | 图形名称，建议只要只用字符、数字、下划线组成 |
| option | String | 属性名称                               |
| value  | String/Numeric/Integer/Array<String>/Array<Numeric>/Array<Integer> | 属性值，根据不同的属性对应相应的值类型 |
