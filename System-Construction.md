# On-Board
## OS  
개발하기 위한 OS 환경 구축  
_- Intel Aero Linux_  
_- Ubuntu_  

### Intel Aero Linux  
1. Install Linux
> 1. Download intel-aero-image-1.6.2.iso  
https://downloadcenter.intel.com/download/27833/Intel-Aero-Platform-for-UAVs-Installation-Files?v=t  
> 2. USB에 intel-aero-image-1.6.2.iso을 write (hash : MD5)
> ![win32_disk_imager](https://a.fsdn.com/con/app/proj/win32diskimager/screenshots/Win32DiskImager-1.0.png/max/max/1)  
> 3. 드론에 키보드, 마우스, 모니터, usb 꽂고 부팅  
_select "USB Device"_  
![select_usb](https://ifh.cc/g/uQmAAh.png)  
_install_  
![install](https://ifh.cc/g/PdhGoX.png)  
_complete_  
![complete](https://ifh.cc/g/af2Cqe.png)  
> 
> 이제부터 리눅스 부팅하면 보이는 쉘  
> ![shell](https://ifh.cc/g/WNlWRj.png)  


2. Upgrade BIOS_Version
> 1. Download aero-bios-01.00.16-r-1.corei7_64.rpm  
https://downloadcenter.intel.com/download/27833/Intel-Aero-Platform-for-UAVs-Installation-Files?v=t  
> 2. USB에 rpm 파일 그대로 넣기  
> 3. 드론에 USB 꽂고 위치 확인  
`fdisk -l`  
![fdisk](https://ifh.cc/g/D4eq4q.jpg)  

