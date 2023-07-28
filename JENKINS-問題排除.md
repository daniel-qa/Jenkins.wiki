## JENKINS 問題排除

* Jenkins 不能啟動時，用命令列啟動，查看錯誤訊息，以下為 JAVA 不符合最低要求造成
```
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF8
Running with Java 8 from C:\Program Files\Java\jdk1.8.0_201\jre, which is older than the minimum required version (Java 11).
Supported Java versions are: [11, 17]
See https://jenkins.io/redirect/java-support/ for more information.
```
安裝JAVA 最低要求版本,即可解決

> 還要設定 **JAVA_HOME,CLASSPATH**，才能正常執行 (一般設定 JAVA_HOME 就可以)


* [Java版本歷史](https://zh.wikipedia.org/zh-tw/Java%E7%89%88%E6%9C%AC%E6%AD%B7%E5%8F%B2)

* [Download the Microsoft Build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-17)

* 查看 java 安裝位置
```
where java 
```



### 啟動錯誤，錯誤 1067


殺掉排程，使用 root 權限啟動

```

在 Windows 10 上，您可以使用以下步驟來通過命令行方式啟動 Jenkins：

打開命令提示字元或 PowerShell：按下 Win + R 鍵，輸入 "cmd" 或 "PowerShell"，
然後按下 Enter 鍵，以打開命令提示字元或 PowerShell。

移動到 Jenkins 安裝目錄：使用 cd 命令切換到 Jenkins 的安裝目錄。
假設 Jenkins 安裝在 C:\Program Files (x86)\Jenkins，則命令如下：

cd "C:\Program Files (x86)\Jenkins"
啟動 Jenkins 服務：在 Jenkins 的安裝目錄中，使用以下命令來啟動 Jenkins 服務：

java -jar jenkins.war

這將啟動 Jenkins 服務，並且您應該在命令行中看到 Jenkins 開始運行。Jenkins 將在默認的 8080 端口上運行。

訪問 Jenkins：完成啟動後，您可以在瀏覽器中輸入 http://localhost:8080/ 來訪問 Jenkins 管理界面。
請注意，上述步驟假設您已經安裝了 Java Runtime Environment (JRE) 或 Java Development Kit (JDK)。

如果您還沒有安裝 Java，請先下載並安裝 Java，然後再執行上述命令。
```