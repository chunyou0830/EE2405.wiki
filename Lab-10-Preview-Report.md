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

### Questions about the topic or our lab
* BOE 是否可以控制直流或步進馬達？

## Compass sensors
### Introduction
* : 。

### Related parts of our lab
##### 1. Install SimpleIDE for Propeller C development
在

### Questions about the topic or our lab
* N/A