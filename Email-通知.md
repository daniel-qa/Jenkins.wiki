https://ithelp.ithome.com.tw/m/articles/10272572

### Email 通知

打開Jenkins，設定Email: 點擊管理 Jenkins > 設定系統 (Configuration) > 拉到下面有一個電子郵件通知(Email Notification)

SMTP 伺服器寫下: **smtp.gmail.com**

勾選 **Use SMTP Authentication** 並輸入寄信人的Gmail帳號密碼。

勾選 使用 **SSL**

SMTP 填寫 **465**


### Outlook SMTP

```
SMTP 伺服器名稱：smtp-mail.outlook.com

SMTP 連接埠：587

SMTP 加密方法： STARTTLS
```

O365邮箱需要使用STARTTLS协议发送邮件，默认不支持。

* 解决办法：

```
-Dmail.smtp.starttls.enable=true
```

修改jenkins.xml文件，添加一行配置 **-Dmail.smtp.starttls.enable=true**，开启对 **starttls** 的支持
原配置文件

```
<arguments>-Xrs -Xmx256m -Dhudson.lifecycle=hudson.lifecycle.WindowsServiceLifecycle -jar "D:\Jenkins\jenkins.war" --httpPort=8080 --webroot="%LocalAppData%\Jenkins\war"</arguments>
```
修改为

```
<arguments>-Xrs -Xmx256m -Dhudson.lifecycle=hudson.lifecycle.WindowsServiceLifecycle -Dmail.smtp.starttls.enable=true -jar "D:\Jenkins\jenkins.war" --httpPort=8080 --webroot="%LocalAppData%\Jenkins\war"</arguments>
```
重启Jenkins，邮件发送成功。


* HTTP ERROR 403 No valid crumb was included in the request


“全局安全設置”中有一個選項“啟用代理的兼容模式”。這有助於解決我的問題。


* Gmail 的安全應用設定
```
“訪問不太安全的應用程序”設置為允許。

之後就可以使用指定的設置發送郵件了。
```

***

* 如何測試 StartTLS？

提前測試以確保服務器能夠處理 StartTLS 非常重要。如果它無法處理 StartTLS，您可能會意外發送大量未加密的電子郵件，因此很容易受到攻擊。

下面是如何從 SendGrid 的 SMTP 服務器測試 StartTLS 的示例。
```
$ telnet smtp.sendgrid.net 25
Trying 167.89.118.58...
Connected to smtp.sendgrid.net.
Escape character is '^]'.
220 SG ESMTP service ready at ismtpd0017p1las1.sendgrid.net
EHLO
250-smtp.sendgrid.net
250-8BITMIME
250-PIPELINING
250-SIZE 31457280
250-STARTTLS
250-AUTH PLAIN LOGIN
250 AUTH=PLAIN LOGIN
```