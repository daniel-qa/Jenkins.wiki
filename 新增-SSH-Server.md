https://ithelp.ithome.com.tw/articles/10306522

* **配置 Publish Over SSH** 

使用 Publish Over SSH 能夠用兩種方法，第一種是創建與配置公鑰與私鑰，第二種則是將 SIT 機器的 User 帳號密碼存在 Jenkins 內在要遠端登入時使用。

本次將會以第二種方法展示


首先，我們要到 管理 Jenkins 的 Plugin Manager 搜尋並安裝 Publish Over SSH 這個 [Plugin](https://plugins.jenkins.io/publish-over-ssh/)。

我們到 管理 Jenkins 的 System Configuration 中，在最下方的設置可以看到 Publish over SSH，點選新增後，我們來逐一填上需要的配置:

SSH Server Name: 為要連線的 Server 命名，這裡命名為 SIT188
```
Hostname: 為要連線的 Server 的 IP 地址，這裡輸入 192.168.1.188
Username: Server 的使用者名稱
Check box 勾選 Use password authentication, or use a different key
Passphrase / Password: Server 的使用者之密碼
```
配置好後，可以點選 Test Configuration 來連線測試

***

* **使用 Publish Over SSH** 


建立 Jenkins 專案：

建立新的專案。選擇「Freestyle project」或其他專案類型。

在專案設定中配置 SSH 執行：

在專案設定中，選擇「**Restrict where this project can be run**」，

並輸入遠端伺服器的名稱或標籤，確保該專案會在遠端伺服器執行。

在「**Build**」區塊中，新增一個「**Execute shell**」步驟。

在該步驟的「Command」欄位，輸入你想要在遠端伺服器執行的指令。這裡你可以使用 SSH 指令來達到目的，例如：

ssh -i /path/to/ssh/key user@remote-server "command_to_execute"

其中 /path/to/ssh/key 是你建立的 SSH 金鑰的路徑，
user 是遠端伺服器的使用者名稱，remote-server 是遠端伺服器的 IP 位址或主機名，
command_to_execute 是你想要在遠端伺服器上執行的指令。

儲存設定：
完成設定後，儲存專案設定。

現在，當你建立這個 Jenkins 專案時，Jenkins 將會透過 SSH 連線到遠端伺服器並執行你指定的遠端程式。

```

```

* 手動觸發 Build Error

```
# Toggle Jenkins Fail
raise RuntimeError(ErrStr)   # raise ErrorType(" Error Message ")
```
