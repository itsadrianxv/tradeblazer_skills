---
title: "FindAllFiles-获取文件夹及子文件夹所有文件名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1142"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1142"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FindAllFiles-获取文件夹及子文件夹所有文件名称

### FindAllFiles-获取文件夹及子文件夹所有文件名称 

```cpp
Bool FindAllFiles(String folderPath, ArrayRef<String> files)
```

**说明：**

> 获取文件夹及子文件夹所有文件名称。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| folderPath    | String | 文件夹路径 |
| files | ArrayRef&lt;string&gt; | 文件夹下文件名称集合 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 获取成功返回True，获取失败返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> paths;
        Bool ret = FindAllFiles("D:\\temp", paths);
        Print("FindAllFiles:" + IIFString(ret, "True", "False") + "," + TextArray(paths));
    }
```
