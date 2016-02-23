# Lab 2 - Booting an embedded Linux system

## Topics
* Booting of an embedded system board
* OS kernel & file system

## Booting of an embedded system board
### Introduction
* Kermit: Serial 與 network 連線用軟體集合總稱
* U-boot: ARM board 用 boot loader
* TFTP: 類 FTP 傳輸協定，用網路進行較小型文件的傳輸
* Steps:

1. 下載並啟動 kermit
2. 下載 u-boot 並安裝到 FAT File system 的 SD Card 內
3. 連接開發板，更新 U-boot
4. 設定 TFTP 與 U-boot 網路

### Related parts of our lab
* 1.1 Install and start kermit for serial terminal
* 1.2 Install/Update U-boot to Nitrogen6X
* 1.3 Setup TFTP Server and boot with Ramdisk

此部份主要進行開發板上基礎環境的準備，包含啟動程式與檔案、連接埠的傳輸協定，並搭配後續 Kernal 與檔案系統的建置。應該盡力確保此部份實作正確，以為後續實驗做好準備。

### Questions about the topic or our lab
N/A

## OS kernel & file system
### Introduction
* Kernal: 系統底層核心。負責包含 file system 與 multi-thread 等驅動工作
* rootfs: Root File System，為檔案系統
* Steps:

1. 下載並安裝 Kernal & rootfs
2. 將 SD 卡格式化為 FAT 檔案系統，安裝 kernal & rootfs
3. 將 SD 卡裝上開發板，進行設定

### Related parts of our lab
* 1.4 Install kernel and rootfs to SD card
* 1.5 Login and configure network for Nitrogen6X

此部份延續前述溝通協定的設定，進行系統底層的環境建置。

### Questions about the topic or our lab
* SFTP 的檔案進入板子之後是否可以直接存放於 rootfs 底下？