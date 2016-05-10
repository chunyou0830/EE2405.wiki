# Lab 10 - Parallax Propeller Servo Control

## Topics
* Motor controls with microcontrollers
* Compass sensors

## Motor controls with microcontrollers
### Introduction
* Servo Motor: 是對用於使用伺服機構的馬達總稱。伺服馬達進行位置定位控制和動作速度控制，轉速可以精確控制，控制範圍廣，可以安定平順等速運轉。還可以根據需求隨時變更速度。在極低速度也可以穩定轉動。能迅速做出正轉、逆轉、加減速。

### Related parts of our lab
##### 1. Center and Test the Continuous Servos , 2. Assemble Your Propeller Boe-Bot
在 1. 部份中，我們將連接伺服馬達至 BOE 上，運行程式供給馬達基準訊號並校準馬達上的電位計，以確保馬達在收到基準訊號的時候不會偏移轉動。校準之後，即可將伺服馬達與車體底盤進行組裝。
##### 3. Test Direction and Speed Control , 4. Ramping to the Next Speed
在 3. 中，我們將運行測試程式，使用 `servo_speed`、`pause` 與 `servo_stop` 函式分別控制馬達的轉速（可正可負）、轉動時間與停止。
在 4. 中，則使用 `servo_setramp` 函式使轉速漸變。
##### 5. Go Certain Distances , 6. Making Polygonal Paths
在 5. 中，則透過馬達轉速、輪徑概略計算固定轉速下的車行距離與車體轉動角度。
經過計算後，我們即可精確控制車體的移動。因此在 6. 中，即可控制車體行走固定的方向、距離，進而使軌跡形成圖形等。
##### Other parts using sensors to navigate
其他部份中，使用各種外部裝置控制馬達，以改變車行方向。例如用觸鬚（Whisker）改變電阻以控制左右轉、紅外線（Infrared Flashlights），或使用超音波感應器進行測距等。

### Questions about the topic or our lab
* BOE 是否可以控制直流或步進馬達？

## Compass sensors
### Introduction
* Compass sensor: 地磁感測器。三維的地磁感應器由三維磁阻感測器、雙軸傾角感測器和計算晶片構成。三維磁阻感測器用來測量地球 磁場，傾角感測器是在磁力儀非水平狀態時進行補償；計算晶片處理磁力儀和傾角感測器的信號以及數據輸出和軟鐵、硬鐵補償。該磁力儀是採用三個互相垂直的磁阻感測器，每個軸向上的感測器檢測在該方向上的地磁強度。

### Related parts of our lab
##### 12. 3-Axis Digital Compass HMC5883L
在 12. 部份中，將使用 BOE 的 I2C 功能與感測器通訊。使用 `i2c_newbus` 開啟 driver ，使用 `compass_init` 初始化感測器。最後使用 `compass_read` 讀取來自 I2C Bus 的資料。

### Questions about the topic or our lab
* N/A