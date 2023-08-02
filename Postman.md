## Postman


### 安裝 Newman 插件

安裝 newman
```
$ npm install -g newman
$ newman -v 
```
>必須選安裝 node和 npm


### Jenkins 配置

1.建置一個  free-style 專案

2.在 build-> 執行 windows 批次指令   (視台平而定)

先測試 newman 是否正常運作
```
C:\Users\qa\AppData\Roaming\npm\newman -v
```

### 運行Newman指令

可以通過 **newman run –h** 查看參數列表
```
-n,  -- 定义运行collection的迭代次数
-e,  --[file|URL]:指定环境变量文件（Json文件）
```

#範例1
$ newman run IES API Test.postman_collection.json


