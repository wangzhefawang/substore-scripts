# substore-scripts

自用 Sub-Store 节点处理脚本备份。

## `rename.js`

源自 `Keywos/rule/main/rename.js`（社区原版备份），用于统一规整节点地区名称与自定义保留标签。

Sub-Store 脚本操作地址：

```text
https://raw.githubusercontent.com/wangzhefawang/substore-scripts/main/rename.js#blkey=MYVPS%3E%F0%9F%8F%A0
```

jsDelivr 镜像地址：

```text
https://cdn.jsdelivr.net/gh/wangzhefawang/substore-scripts@main/rename.js#blkey=MYVPS%3E%F0%9F%8F%A0
```

常用参数（以 `#` 开头，`&` 拼接）：

- `out=cn|en|quan|flag`：输出格式，默认中文。
- `in=cn|en|quan|flag`：输入识别格式，默认自动判断。
- `blkey=A+B>C`：保留自定义关键词，`>` 表示替换。
- `flag`：在节点名前加国旗。
- `clear`：过滤流量、到期、官网等信息节点。
- `nm`：保留未识别地区的节点。
- `one`：单节点地区去掉 `01` 序号。
