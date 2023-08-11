## Jenkins 中文亂碼問題

https://blog.miniasp.com/post/2015/12/24/Jenkins-on-Windows-03-Avoid-messy-words-in-log-messages

### 問題描述

* 使用 Jenkins 有幾個很重要的觀念：

Jenkins 主要使用 Java 開發的，而 Java 雖然預設採用 Unicode 編碼，但 Java 為了 Windows 相容性考量，

**跟 I/O 相關的編碼還是以系統預設的 non-Unicode 編碼為主**，也就是 **Big5 編碼**。

Jenkins 使用許多 **Plugins (外掛) 或 Build steps (建置步驟) 其實都是透過 命令提示字元 (Command Prompt) ( cmd.exe ) 來執行指令**，

而 **Windows 命令提示字元，也是以 non-Unicode 編碼為主，也就是 Big5 編碼**。


**因為 Java 與 Windows 皆採用 non-Unicode 編碼為主，也就是 Big5 編碼**，照理說，在大部分的情況下，**只要「不使用」Unicode 就不會有問題，對吧**？

但這不可能啊！**因為有許多程式早就以 Unicode 為主了，我舉一個最簡單的例子：Git**

我們使用 **Git 工具建立的每個版本都需要填寫紀錄 ( Log )，而所有的 Git Log 都預設採用 Unicode 編碼，如果你用 Big5 編碼來儲存 Log 訊息，當你 Push 到 GitHub 或其他遠端儲存庫平台後，看到的就只會是亂碼**，所以我可以說：Git 只支援 Unicode 編碼的訊息文字。



這裡我們最常用的就是 950 代表大五碼 (Big5)，而 65001 就是常見的 [UTF-8](https://en.wikipedia.org/wiki/UTF-8) [Unicode](https://en.wikipedia.org/wiki/Unicode) 編碼。

因此，請開啟你目前所有的 Jenkins 專案組態設定，將自訂的「執行 Windows 批次指令」的第一行都加上以下命令：chcp 65001

```
chcp 65001

echo 測試中文

```


看到一點點亂碼好像無傷大雅，大不了都改成 Unicode 就可以了，

只是很多時候不是你說想改成 Unicode 就可以改成 Unicode 的，
所以學會這些技術的細節，唯一的好處就是你比較有方向知道如何設計解決方案。