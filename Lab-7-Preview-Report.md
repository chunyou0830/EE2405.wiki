# Lab 7 - Debugging and Profiling Techniques

## Topics
* Source code debugger
* System emulator (e.g., QEMU)

## Source code debugger
### Introduction
* gdb: 全稱是 GNU Debugger，是一個 Linux 底下，命令列模式的 debugger。若使用 C, objective C, C++, FORTRAN, Pascal, Ada 等語言，並使用來自 gnu 的編譯器進行編譯，就可以拿 gdb 來除錯。

### Related parts of our lab
##### 2. GDB on Linux host
##### 3. Running a Yocto Image in QEMU
##### 4. GDB on Nitrogen6X
##### 5. GDBserver on Nitrogen6X
此三部份中，將分別在 Linux、Nitrogen6X 上透過 GDB 進行 Debugging 的常見動作。如加入中斷點、變數監看、逐步執行等功能。在 Part 3 中，則將使用 QEMU 模擬一台虛擬機，運行 gdb server，以遠端進行 Debug。
### Questions about the topic or our lab
* GDB 是否有辦法監看記憶體 Stack 與 Heap 等資料？

## System emulator
### Introduction
* QEMU: 是一套模擬處理器的自由軟體。經由 kqemu 加速器，QEMU 能模擬至接近真實電腦的速度。可以模擬 x86、AMD64、MIPS R4000、ARM v6, v7、Sun SPARC sun3 與 PowerPC 等架構。
* oprofile: oprofile 是 Linux 平台上的性能分析工具。支援基於事件採樣（event based sampling）和基於時間的採樣（time based sampling）。Event Based 是基於特定事件發生時進行採樣；而 Time Based 則是借助 OS Clock Interrupt 的機制，每個Interrupt 都會記錄採樣。

### Related parts of our lab
##### 3. Running a Yocto Image in QEMU
##### 6. Oprofile on Nitrogen6X (Webcam or OV5642)
Part 3 中，將在 Linux Host 中運行 QEMU 虛擬機，其中運行 gdb server。透過 Linux Host 中的 gdb 與 VM 中的 gdb server 互相溝通。模擬開發板實際環境，進行如 Part 5 的遠端 debug。
在 Part 6 中，將實際在 Nitrogen6X 中進行影片串流，並使用 oprofile 進行 CPU Time 監控。
### Questions about the topic or our lab
* oprofile 在抽樣時是否本身會影響採樣結果？