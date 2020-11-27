# On-Board
개발하기 위한 OS 환경 구축  
_- Intel Aero Linux_  
_- Ubuntu_  

## Intel Aero Linux  
### Install Linux
1. Download intel-aero-image-1.6.2.iso  
https://downloadcenter.intel.com/download/27833/Intel-Aero-Platform-for-UAVs-Installation-Files?v=t  
2. USB에 intel-aero-image-1.6.2.iso을 write (hash : MD5)
![win32_disk_imager](https://a.fsdn.com/con/app/proj/win32diskimager/screenshots/Win32DiskImager-1.0.png/max/max/1)  
3. 드론에 키보드, 마우스, 모니터, usb 꽂고 부팅  
_select "USB Device"_  
![select_usb](https://ifh.cc/g/uQmAAh.png)  
_install_  
![install](https://ifh.cc/g/PdhGoX.png)  
_complete_  
![complete](https://ifh.cc/g/af2Cqe.png)  


[이제부터 리눅스 부팅하면 보이는 쉘]  
![shell](https://ifh.cc/g/WNlWRj.png)  
***

### Upgrade BIOS_Version (aero-01.00.11 -> aero-01.00.16)
1. Download aero-bios-01.00.16-r-1.corei7_64.rpm  
https://downloadcenter.intel.com/download/27833/Intel-Aero-Platform-for-UAVs-Installation-Files?v=t  
2. USB에 rpm 파일 그대로 넣기  
_- USB type은 FAT32_
3. 드론에 USB 꽂고 위치 확인  
`fdisk -l` -> /dev/sda1  
![fdisk](https://ifh.cc/g/D4eq4q.jpg)  
4. rpm 파일 마운트  
`ls`_하면 media/ 디렉토리 확인 가능_    
_media/ 디렉토리에 usb생성_  
`mkdir /media/usb`  
_/media/usb에 fat형식으로 마운트 (USB의 위치 잘 확인하여 /dev/sda1 변경)_  
`sudo mount -t vfat /dev/sda1 /media/usb`  
_aero-bios-01.00.11 version 삭제_  
`cd /media/usb`  
`rpm -ev aero-bios-01.00.11-r1.corei7_64`  
_aero-bios-01.00.16 version으로 upgrade_  
`rpm -i aero-bios-01.00.16-r1.corei7_64.rpm`  
`aero-bios-update`  
`reboot`  

[complete]  
`aero-get-version.py`  
![bios_complete](https://ifh.cc/g/w7YJPz.jpg)  
***  

### Upgrade FPGA_Version (0xff -> 0xc2)  
1. Upgrade  
`cd /etc/fpga`  
`jam -aproram aero-rtf.jam`  

[complete]  
`aero-get-version.py`  
![fpga_complete](https://ifh.cc/g/G8JPzY.jpg)
***

### AeroFC firmware version (unknown -> 1.6.5)  
1. Update Firmware  
`cd /etc/aerofc/px4`  
`aerofc-update.sh nuttx-aerofc-v1-default.px4`  

[complete]  
`aero-get-version.py`  
![firmware_complete](https://ifh.cc/g/8R6ERy.jpg)
***