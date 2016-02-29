# Lab 3 - Kernel Recompilation and Root Filesystem Modification

## Topics
* Cross-compiler tool chains
* CMake

## Cross-compiler tool chains
### Introduction
* Cross-compiler: 亦即在一個工作環境中，編譯出另外一個工作環境所能執行的程式的編譯器。在本實驗中，將在 Linux 中編譯 ARM Board 能夠執行的程式，因此需要 Cross-compiler 產生 Nitrogen6X 能夠執行的執行檔。
* gnueabihf:
    * gnu: GNU System
    * eabi: Embedded Application Binary Interface for the ARM Architecture，嵌入式二進位應用程式接口。為控制應用程式與 OS 之間，或與其他程式之間的低階 Interface。
    * hf: Hard float，硬浮點。即將代碼直接編譯後發送給浮點運算單元（FPU）或硬體浮點處理器執行。不使用浮點運算函式庫的優點在於提昇性能。
* gcc-arm-linux-gnueabihf:  The GNU C compiler for armhf architecture

### Related parts of our lab
##### 2. ARM GCC installation (A cross-compiler tool chain on the Ubuntu Linux)
此部份中，將安裝 ARM GCC 與 g++，並使用該編譯器將 Lab 1 中的 helloworld.c，編譯成可供 Nitrogen6X 能夠執行的執行檔。而後，透過 tftp 將執行檔傳送到開發板上執行。
##### 3. Kernel compilation
此部份中，將使用前述的 gcc-arm-linux-gnueabihf 編譯器重新編譯 kernal。

### Questions about the topic or our lab
N/A

## CMake
### Introduction
* OpenCV: Open Source Computer Vision Library，為一跨平台的電腦視覺函式庫。主要用於即時圖像處理與識別等功能。
* cmake: Cross Platform Make，是開源的自動化建置系統。目的是提供不同平台之間共同的編譯環境。透過標準建構檔，可建構一個標準化的編譯流程。

### Related parts of our lab
##### 4. Modify Root Filesystem
此部份中，將會把現有的 ext3 rootfs 複製一份。將 OpenCV 安裝到新的 rootfs 中，並使用 Cross-compile 編譯一 OpenCV 程式。
##### 5. Test the new kernel and rootfs
此部份中，將自 rootfs 中產生一份映像檔，並使用前述 OpenCV 程式對一個 jpg 圖片檔套用濾鏡效果。

### Questions about the topic or our lab
N/A