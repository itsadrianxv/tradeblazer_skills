---
title: "PrintClear-清空控制台输出信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1137"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1137"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PrintClear-清空控制台输出信息

### PrintClear-清空控制台输出信息

```cpp
void PrintClear()
```

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| 智大领峰V1.0.0.0 | 添加 ||

**说明：**

> 在超级图表控制台中清空所有输出信息。

**参数：** 无

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
    	PrintClear()；
        Print("开盘价格:"+Text(Open));//控制台会先清空然后输出，保留最后一个bar的输出
    }
```
