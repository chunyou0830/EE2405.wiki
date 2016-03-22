# Lab 6 - Building a Root File System

## Topics
* Root file system build tools (do not limited to Linux or Yocto)

## Root file system build tools
### Introduction
* Yocto: 是一個用來協助建立 Linux 嵌入系統的專案。Yocto 包含建立客製 Linux 發行版本的各種工具，可以讓對 Linux 嵌入系統不熟的人也可透過這個工具來建立自已的 Linux 發行版本。Yocto 使用 layers 來組織套件。
    * GIT: 一種分散式版本控制軟體。版本控制軟體能記錄任何專案內各個程式碼或模組的改動歷程，並為每次改動編上序號。
* BitBake: 一種軟體組建自動化工具程式，以 Python 語言製作。功能類似於 make，特別針對於嵌入式 Linux 交叉編譯器環境所設計研發。

### Related parts of our lab
##### 1. Get source codes
##### 2. Setup the build system
##### 3. Build an image
##### 4. Get Yocto-built images
##### 5. Prepare to use the new kernel and the new rootfs
此五部份中，將自 git 上下載 Yocto 的分支版本，準備好並使用 BitBake 環境編譯 core image。將新的 kernel 編譯完成後，透過 tftp 傳入板子並重新開機。 
##### 6. Add packages to new image
此部份將練習添加 SSH Server 套件至 Yocto，並使用 SSH 進行遠端操作。 
##### 7. Create a custom layer
Yocto 使用 Layers 的結構組織各種套件。此部份將練習如何新增一個 layer，內含有自訂的程式功能。
### Questions about the topic or our lab
* 為何選用 Yocto？與其他 Build tools 的差異主要為何？