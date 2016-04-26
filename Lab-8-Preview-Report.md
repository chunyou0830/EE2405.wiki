# Lab 8 - Introduction to Linux device drivers

## Topics
* Linux device driver
* GPIO and I2C

## Linux device driver
### Introduction
* scull: 全稱為 Simple Character Utility for Loading Localities，作用是讓使用者可把一塊記憶區當成字元裝置來使用。 Scull 所驅動的目標裝置是一塊記憶區，不需依賴任何特殊硬體，只要有 Linux 平台就可以編譯執行。

### Related parts of our lab
##### 2. Compile the scull driver for Linux PC
##### 3. Explore scull driver's internal with printk()
##### 4. Repeat the driver testing procedure on Nitrogen6X
在 2. 與 3. 部份中，將在 Linux PC 上測試 scull device 的驅動程式，了解驅動程式之運作模式，並透過驅動程式對裝置進行讀寫。
在 4. 部份中，將在 Nitrogen6X 上重複 2. 3. 的測試。
### Questions about the topic or our lab
* N/A

## GPIO and I2C
### Introduction
* GPIO: 通用型之輸入輸出（General Purpose I/O）的簡稱，功能類似8051的P0—P3，其接腳可以供使用者由程式控制自由使用。
* I2C: Inter-Integrated Circuit，中文譯為積體電路匯流排。是一種串列通訊匯流排。為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。

### Related parts of our lab
##### 5. GPIO on Nitrogen6x
此部份中，我們將使用 GPIO 對 Nitrogen6X 上（或是連接的 DIDO 板）對應 IO 腳位的裝置進行控制。

### Questions about the topic or our lab
* N/A