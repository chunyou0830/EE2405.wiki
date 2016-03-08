# Lab 4 - NFS root for embedded development and camera

## Topics
* Network file systems

## Network file systems
### Introduction
* NFS: Network file system，網路檔案系統。主要目的是讓 Unix-Like 的主機之間，使 NFS Client 掛載 NFS Server，以存取對方分享的資源。NFS 主要透過 Remote Procedure Call（RPC）軟體啟動。RPC 就是讓用戶端電腦上所執行的程式可以呼叫遠端電腦的程式來幫其執行相關服務，然後再將結果傳回給用戶端。

### Related parts of our lab
##### 2. NFS Mounting
此部份中，將在 Ubuntu 主機上設定 NFS 伺服器，重新編譯 Kernel 供 Nitrogen6X 使用。並掛載 NFS。
##### 3. NFS root
此部份中，將使用 NFS 目錄建構 root file system，並設定 U-boot 環境。
##### 4. Boot Nitrogen6X with NFS
此部份中，將設定 DNS 後，透過網路進行開機。運行先前的 helloworld_arm 以測試結果。

### Questions about the topic or our lab
N/A