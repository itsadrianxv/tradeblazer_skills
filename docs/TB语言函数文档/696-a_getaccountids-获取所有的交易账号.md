---
title: "A_GetAccountIDs-获取所有的交易账号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=696"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "696"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetAccountIDs-获取所有的交易账号

**说明：**

获取所有的交易账号。

**参数：**
|参数名|类型|说明|
|-|-|-|
|rangeType|Integer|1获取所有账号,2获取已登录账号|
|accountIDs|ArrayRef<AccountInfo>|出参,存储符合条件的所有交易账号|

**返回值：**
|类型|说明|
|-|-|
|Bool|True,执行成功;False,执行失败|
 	                  	
**示例：**
```cpp
Events
    OnReady()
    {
        Array<AccountInfo> accountIDs;
		Bool ret = A_GetAccountIDs(1,accountIDs);
		Print("获取所有账号:"+IIFString(ret,"True","False")+","+TextArray(accountIDs));
		ArrayClear(accountIDs);
		ret = A_GetAccountIDs(2,accountIDs);
		Print("获取已登录账号:"+IIFString(ret,"True","False")+","+TextArray(accountIDs));
    } 
```
