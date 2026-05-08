---
title: "A_UnbindTradeAccount-解绑交易帐号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=787"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "787"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_UnbindTradeAccount-解绑交易帐号

### A_UnbindTradeAccount-解绑交易帐号

```cpp
Bool A_UnbindTradeAccount(Integer accountIndex)
```
**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.5.4 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

**说明：**

> 解绑交易帐号，账户索引为-1时为解绑所有交易账户 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex      | Integer  | 账户索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnReady()
    {
   		//解绑第一个账户
        Bool ret = A_UnbindTradeAccount(0);
        Print("A_SetBlackList:" + IIFString(ret, "True", "False") );
    }

```
