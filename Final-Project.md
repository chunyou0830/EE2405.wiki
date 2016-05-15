## Title
公路自動巡航系統 Highway Autopilot System
## Objective
長途公路的自動巡航主要有幾個偵測與運算重點：車道辨識、前車距離感應、左右車道車輛感應與車道切換。
* 使用 BoeBot 作為車輛本體，感應由 BoeBot 傳給 Nitrogen6X 進行計算後，再將計算結果回傳給 BoeBot。
* 車道辨識：使用 BoeBot 裝載 WebCam（或外接相機模組）進行車道影像擷取，使用 XBee（或其他無線傳輸模組）傳送擷取的資料至 Nitrogen6X 進行影像處理。
* 前車距離感應：使用 BoeBot 裝載的超音波感應器進行前方車輛或障礙物的距離感應。
* 左右車道感應與切換：使用額外的超音波感測器向左後與右後方進行距離感應。切換車道時，打出左/右方向燈。

## List of software or hardware components for midterm
### Software
* OpenCV webcam capture, edge detection, perspective transformation program
* Ultrasonic data capture and calculation program
* Indicator LED control program

### Hardware
* Nitrogen6X board
* USB Webcam
* Ultrasonic sensors
* LED
* BoeBot

## References
* [OpenCV Tutorial](http://ccw1986.blogspot.tw/2013/09/learningopencv.html)
* [Wireless Camera with Arduino and the CC3000 WiFi chip](https://www.openhomeautomation.net/wireless-camera/)
* [Opencv Tutorial 3: How to capture and save image.wmv](https://www.youtube.com/watch?v=oTTiMCFZRo8)
