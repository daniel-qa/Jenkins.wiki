## 設置 Robot Framework

https://plugins.jenkins.io/robot/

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

點選 **Add post-build action** > 選擇 **Archive the artifacts**

在 File to archive 中輸入 :

```
   report\*.html, report\*.xml
```
* 設定 **Directory of Robot output**

```
report\ 
```

* 設定 Thresholds for build result

下方的 Thresholds for build results 則是一種判定測試總結果為PASS為FAIL的機制

如果設定 80, 那個通過的測試比例若高於或等於 80%, 整體測試結果就是PASS

反之即為Fail

* Use thresholds for critical tests only

僅對關鍵測試使用閾值

指定將構建標記為不穩定或通過的閾值。 閾值以通過的測試與運行的測試總量的百分比來表示。 

通過百分比低於藍色閾值的構建將被標記為不穩定，而通過百分比低於黃色閾值的構建將產生失敗的構建。

如果選擇“僅對關鍵測試使用閾值”，則閾值將與關鍵測試的通過率進行比較，而不是與所有測試的通過率進行比較。

***
###  無法顯示Robot Framework報告

* 原因:
```
升级jenkins后，jenkins增加的内容安全策略，默认情况下，是禁止执行javascript,css等资源的。
```
* 解决方案：
```
在 jenkins 的 jenkins.xml文件内，<arguments> 加入“-Dhudson.model.DirectoryBrowserSupport.CSP=”，
最后重启jenkins服务即可

-D後面接參數值


一般預設位置
C:\Program Files\Jenkins\jenkins.xml
C:\Program Files (x86)\Jenkins\jenkins.xml
```
Opening Robot Framework report failed

必須對Jenkins做額外設定, 打開Jenkins主頁面, 點選 **Manage Jenkins** > 找到 **Script Console**
輸入如下內容, 按下 Run
```
  System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "")
```

命令列指令
```
java -Dhudson.model.DirectoryBrowserSupport.CSP= -jar jenkins.war
```