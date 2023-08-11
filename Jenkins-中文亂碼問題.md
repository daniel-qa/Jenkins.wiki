## Jenkins 中文亂碼問題

https://blog.miniasp.com/post/2015/12/24/Jenkins-on-Windows-03-Avoid-messy-words-in-log-messages

### 問題描述

* 使用 Jenkins 有幾個很重要的觀念：

Jenkins 主要使用 Java 開發的，而 Java 雖然預設採用 Unicode 編碼，但 Java 為了 Windows 相容性考量，**跟 I/O 相關的編碼還是以系統預設的 non-Unicode 編碼為主**，也就是 **Big5 編碼**。

Jenkins 使用許多 **Plugins (外掛) 或 Build steps (建置步驟) 其實都是透過 命令提示字元 (Command Prompt) ( cmd.exe ) 來執行指令**，而 **Windows 命令提示字元，也是以 non-Unicode 編碼為主，也就是 Big5 編碼**。