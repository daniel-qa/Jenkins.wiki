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

### 發布 Robot Framework 測試報告

跑完測試腳本後, 還要讓 Jenkins 替我們發布 Robot Framework 的測試報告

在發布測試報告之前, 必須先封存測試後的資料

Jenkins才知道要去哪邊存取這些執行結果

找到 Post-build Actions區塊

點選 Add post-build action > 選擇 Archive the artifacts

在 File to archive 中輸入 :

```
   report\*.html, report\*.xml
```
* 設定 Directory of Robot output

```
report\ 
```

* 設定 Thresholds for build result

下方的 Thresholds for build results 則是一種判定測試總結果為PASS為FAIL的機制

如果設定 80, 那個通過的測試比例若高於或等於 80%, 整體測試結果就是PASS

反之即為Fail

[?](http://192.168.0.244:8080/view/Jobs/job/Monitor%20Skrates%20%E7%99%BB%E5%85%A5/configure#)

