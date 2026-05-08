---
title: "FileAppend-在指定文件中追加一行字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1145"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1145"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FileAppend-在指定文件中追加一行字符串

### FileAppend-在指定文件中追加一行字符串 

```cpp
Bool FileAppend(String strPath,String strText,bool async = true)
```

**说明：**

> 在指定文件中追加一行字符串。 

注意：文件路径不能直接写在C盘下"C:\\log.tbf"，需要在C盘下新建文件夹写入"C:\\file\\log.tbf"。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strPath  | String  |指定文件的路径，请使用全路径表示，并使用\\做路径分割符，否则会执行失败|
| strText  | String  |输出的字符串内容|
| async    | Bool    |是否异步操作文件，默认异步|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 执行成功返回True，执行失败返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Bool ret = FileAppend("D:\\aaa", "Close"+Text(Close));
        Print("FileAppend:" + IIFString(ret, "True", "False"));
    }
```
