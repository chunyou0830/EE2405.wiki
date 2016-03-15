# Lab 5 - Serial Data Capture with Web Integration

## Topics
* Accelerometers
* Web framework like ruby on rails, django, etc.

## Accelerometers
### Introduction
* Accelerometers: 即加速度感應器，用於感測裝置自身運動加速度的感應器。本次實驗所使用的 FRDM-KL25Z，是由 Freescale 製造的微控制器擴充板。板上配有三軸加速度感應器、觸摸感應器以及 RGB LED，並透過 USB 進行連線。
* SSH: Secure Shell，為一項建立在應用層和傳輸層基礎上的安全協定，為電腦上的殼層提供安全的傳輸和使用環境。相較於FTP、POP 或 telnet 等未經加密的傳輸協定，SSH 對所有傳輸的資料進行加密，可以防止遠端連線過程中的資訊洩漏，也能夠防止 DNS 或 IP 欺騙。
    * OSI: Open System Interconnection Reference Model，開放式系統互聯通訊參考模型，由 ISO 制定，試圖使各種電腦在世界範圍內互連為網路的標準框架。由上而下分為應用層、表現層、會議層、傳輸層、網路層、資料鏈路層、實體層。
* Httpd: HTTP daemon 之意。由伊利諾大學國家超級電腦應用中心開發的自由伺服器軟體。

### Related parts of our lab
##### 2.Use ssh to login Nitrogen6X
##### 3.Run the example communication program
此兩部份中，將先使用 SSH 與 Nitrogen6X 連線。並運行測試程式，測試 Nitrogen6X RS-232 埠口與 USB 的資料傳輸。 
##### 4.Setup an httpd server on Nitrogen6X
此部份中，將於 Nitrogen6X 中運行 httpd 伺服器，瀏覽 index_example.html 頁面進行測試，並設定開機自動啟動伺服器。
##### 5.Capture data from a 3-axis accelerometer (FRDM-KL25Z)
##### 6.Using 3-axis accelerometer (FRDM-KL25Z) and httpd server on Ubuntu
此兩部份中，將於 Nitrogen6X 上運行測試程式，透過 USB 與 FRDM-KL25Z 的 OpenSDA 埠口連線。從 FRDM-KL25Z 獲取加速度感應器數據，並分別從 kernal 與遠端的瀏覽器中讀取資料。

### Questions about the topic or our lab
* FRDM-KL25Z 上的 OpenSDA 與 KL25Z USB 埠口有什麼差異？

## Web framework like ruby on rails, django, etc.
### Introduction
* Ruby on rails: 簡稱 ROR 或 Rails，是一個使用 Ruby 語言撰寫的 MVC 開源網頁應用框架。以自然、簡潔、快速著稱，全面支援物件導向程式設計。
* Django: 是一個由 Python 寫成的 MVC 開源網頁應用框架。注重元件的重用性和「可插拔性」，敏捷開發和 DRY 法則（Don't Repeat Yourself）。
    * MVC：是軟體工程中的一種軟體架構模式，把軟體系統分為三個基本部分：模型（Model）、視圖（View）和控制器（Controller）。Controller 負責轉發請求，對請求進行處理。View 為介面設計人員進行圖形介面設計。Model 則是程式設計師編寫程式應有的功能、資料庫專家進行資料管理和資料庫設計。

### Related parts of our lab
N/A

### Questions about the topic or our lab
* 其他語言如 PHP 或 Javascript 寫成的網頁框架，與 ROR 或 Django 比較的優缺點？