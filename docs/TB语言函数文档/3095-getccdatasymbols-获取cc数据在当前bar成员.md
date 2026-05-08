---
title: "GetCCDataSymbols-获取CC数据在当前bar成员"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3095"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3095"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetCCDataSymbols-获取CC数据在当前bar成员

```
Integer GetCCDataSymbols(StringArray codes)
```

**变更记录：**
| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.4.1.5 | 添加 ||
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.88 | 添加 ||

**说明：**

> 获取当前策略应用商品CC数据在当前bar成员

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| codes | StringArray | [出参]当前bar成员名称集合|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前bar成员名称集合大小 |

**示例：**

```
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(TradingDate <> TradingDate[1])
        {
            Array<String> codes;
            Commentary("CC数据成分:");
            Integer size = GetCCDataSymbols(codes);
            Commentary("CC数据成分数量:"+Text(size));
            Integer i = 0;
            For i = 0 To size - 1
            {
                Commentary("成分:" + codes[i]);
            }
        }
    }
```
