## Title
自動駕駛與停車系統
## Objective
### Midterm
* 使用三軸加速度感應器進行車輛移動狀況模擬，並將移動軌跡紀錄在網頁上。
* 使用 Nitrogen6X 並加上 USB Webcam 擷取影像，並使用 OpenCV 做影像邊緣偵測。

### Final
* 使用 BoeBot 作為車輛本體。影像擷取使用 BoeBot 裝載的 WebCam（或外接相機模組）進行。同時使用 BoeBot 裝載的超音波感應器進行周圍距離資訊擷取。
* 使用 XBee（或其他無線傳輸模組）傳送擷取的資料至 Nitrogen6X 進行影像處理，並加上超音波感測器讀取的資料進行行駛操作或停車路徑規劃。
* 將路徑規劃資料透過 XBee 回傳給 BoeBot，進行駕駛操作。

## List of software or hardware components for midterm
### Software
* OpenCV webcam capture and edge detection program for Nitrogen6X
* Accelerometers data capture and simulation web page

### Hardware
* Nitrogen6X board
* USB Webcam for Nitrogen6X
* Accelerometers for Nitrogen6X

## References
* [OpenCV Tutorial](http://ccw1986.blogspot.tw/2013/09/learningopencv.html)
* [Wireless Camera with Arduino and the CC3000 WiFi chip](https://www.openhomeautomation.net/wireless-camera/)
* [Opencv Tutorial 3: How to capture and save image.wmv](https://www.youtube.com/watch?v=oTTiMCFZRo8)
