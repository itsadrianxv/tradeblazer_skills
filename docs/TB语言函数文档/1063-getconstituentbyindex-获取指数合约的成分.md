---
title: "GetConstituentByIndex-获取指数合约的成分"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1063"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1063"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetConstituentByIndex-获取指数合约的成分

### 31.25 GetConstituentByIndex-获取指数合约的成分

```
Bool GetConstituentByIndex(String name, ArrayRef<String> constituent)
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.0.0 | 添加 ||

**说明：**

> 获取指数合约的成分。

**参数：**


**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```
Events
	OnInit()
    {
        Array<String> constituent;
        bool ret = GetConstituentByIndex(Symbol,constituent);
        Print("ret = "+IIFString(ret,"True","False") + ",constituent = " + TextArray(constituent));
    }
```
