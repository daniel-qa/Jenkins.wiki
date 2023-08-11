## 設置 Robot Framework


https://tw.coderbridge.com/series/1192363370c740e380a5437440013cd5/posts/4903907a16864f5ebd89077203aee617


## 安裝 Robot Framework Plugs

 安裝 [Robot Framework](https://plugins.jenkins.io/robot)

 這個選項可以讓我們在工作主頁面看到 Robot Framework的建置結果

## 在Jenkins建立Robot Frameowrk任務

### 1.建立新任務

  test_robot

### 2.設定任務工作區域, 用來存放每次執行的結果

可以選擇設定自定的 workspace 位置

### 3.執行 robot framework 自動腳本


* hello.robot
```
*** Test Cases ***
Say Hello World
    Log    Hello, World!
```

* 執行 
```
robot hello.bat
```

* 執行(有參數)

執行使用 robot command 運行測試

(**--name 參數**用來指定測試報告名稱, **--outputdir** 則用來指定報告書出路徑)

```
robot  --name testWEB  --outputdir %WORKSPACE%\report  test.robot 

```