## Title
公路自動巡航

## Motive

自動駕駛是近年來各大科技公司致力發展的方向之一。在自動駕駛技術尚未完全成熟之前，能夠較為筆直且單純的自動巡航駕駛（Auto Pilot）成為各大車廠的臨時性方案。例如 Tesla 所推出的自動巡航功能，雖然仍然不如 Google 自駕車的全能與安全，但其技術較為入門單純，十分值得作為練習的題目之一。

## Implement Methods

全車共設有兩個感應裝置：前置超音波感應器，與後置攝影機。此二環境訊號分別處理後，再提供給 BoeBot 進行馬達轉向、煞車與 LED 方向燈控制。

### 第一部份：後置攝影機影像無線傳輸
#### 硬體結構
此部份將 Logitech C310 網路攝影機透過 USB OTG 接至 LinkIt Smart 7688 Duo 開發板上。7688 Duo 之供電自麵包板上自行接出 5V 的 USB 線供電。7688 Duo 中裝有 Linux based OpenWRT，在其中運行 mjpg streamer，使其成為一個 IP Camera。
使電腦或 Nitrogen6X 與 7688 Duo 連線至同一個區域網路。運行處理程式後，將結果透過 XBee 回傳給 Boebot 進行馬達轉速差的修正。

#### 程式設計
1. 基本函式：處理程式透過 OpenCV 進行設計。首先持續的從 IP Source 抓取 mjpeg 圖幀。每一圖幀先使用 `cvtColor` 函式轉為灰階影像，透過 `Canny` 函式進行邊緣偵測，最後使用 `HoughLines` 函式偵測直線。
2. 過濾：偵測所有直線之後，透過 Hough Lines 每條線之 theta 值排除垂直與水平線（幾乎不可能是車道線的斜率）。再計算剩下的直線中，每條線於圖片上緣的起點座標（縱軸座標值 = 0），排除橫軸座標太偏左或偏右者（較不可能是Boe-Bot所在車道線的直線起點）。
3. 計算：最後剩下直線中，將所有起點座標的橫軸座標值進行平均。若該平均值位在 160 ± 20 px 的範圍內（也就是整張圖片的中央左右），則表示左右車道線的消失點聚焦於圖片中央，故判別為車體未偏移；若平均值小於該範圍，則表示車體行進方向偏右，反之則偏左。

### 第二部份：超音波距離感應
#### 硬體結構
此部份直接使用 BoeBot 上原本就設有的 Ultrasonic Sensor 與 Servo Motor，透過 BoeBot 直接讀取處理。

#### 程式設計
1. 伺服馬達控制：由於只有一個感應器，因此使用程式控制伺服馬達，進行左右如雷達的掃描動作。
2. 使用 Propeller-C 的 `ping_cm` 函式在馬達進行完轉向動作後，進行距離量測，並儲存至全域變數內。

### 第三部份：馬達控制
#### 硬體結構
此部份直接使用 BoeBot 上原本就設有的左右輪 Servo。

#### 程式設計
1. 車道變換與轉向：此部份資料主要由 Ultrasonic Sensor 提供。若前方車速過慢（即 ping 距離太小），則 Boebot 會開始減速。減速至一定值時，則會開始使逐步修改左右輪的 drive speed，進行左右車道切換。透過全域變數紀錄目前所在車道，若在最內線或最外線車道時，不會往外切出。
2. 左右輪馬達轉速差修正：此部份資料主要透過 Webcam 提供。若車體左偏，則在單邊馬達原本的 drive speed 上多增加 20% 的馬達出力，讓車體偏向回車道中央。

## Problems Encountered and Solution

* 原本影像無線傳輸架構希望使用 Serial JPEG Camera 並透過藍芽進行序列傳輸，然因藍芽訊號較為不穩，且程式也要另外撰寫，因此後來改使用 IP Camera 的形式並自架無線 AP 取代之。後來在傳輸影像時，由於發現 latency 過高，長達 6 ~ 8 秒，因此將車輛端的 frame rate 降低為 3 ~ 5 fps，解析度降低為 320*172 px，並將電腦 OpenCV 端的處理速度加快，以解決延遲過高以及 buffer 讀取不及的問題。
* 由於使用霍夫直線偵測，因此當攝影機角度過大時，容易拍到所在車道以外的車道線。當其他不相關的車道線也納入計算時，就會產生偏差。原本上網搜尋後，希望能透過與前一幀比對的方式，計算每條線的權重比例，進而過濾不相干的線條，但因為時間有限未能做成。
* 原本範例中 `XBee` 物件宣告在 `MainWindows` 底下，因此 `ImageProcess` 無法直接存取，解決方法則將 `XBee` 物件直接於 `ImageProcess` 初始化時宣告之。另外，使用 `XBee` 傳輸時，由於原先給的範例程式有 delay 等待回應。但在控制車輛時，獲取指令的頻率應該要更快以追求控制即時性，因此將 delay 並等待回應的程式碼刪除。

## Supplements
* [Youtlbe 播放清單連結](https://www.youtube.com/playlist?list=PL01sismmptWJDAm9lDQD8BpnGx5VQoIk9)
* [OpenCV ImageProcess](https://github.com/chunyou0830/EE2405/blob/master/Final/qt_opencv_2015/ImageProcess.cpp)
* [Boebot Control](https://github.com/chunyou0830/EE2405/blob/master/Final/bot_control/bot_control.c)