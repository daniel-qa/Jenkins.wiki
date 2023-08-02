https://ithelp.ithome.com.tw/m/articles/10272572

### Email 通知

打開Jenkins，設定Email: 點擊管理 Jenkins > 設定系統 (Configuration) > 拉到下面有一個電子郵件通知(Email Notification)

SMTP 伺服器寫下: **smtp.gmail.com**

勾選 **Use SMTP Authentication** 並輸入寄信人的Gmail帳號密碼。

勾選 使用 **SSL**

SMTP 填寫 **465**



* Gmail 的安全應用設定
```
“訪問不太安全的應用程序”設置為允許。

之後就可以使用指定的設置發送郵件了。
```