# Design Centralized Unmanned Aerial System for Drone Swarm
### 기존 시스템  
* 오픈소스 Ground Control System(GCS) 프로그램 사용  
_ex. QGroundControl, MissionPlanner, ..._  
* 각각의 드론에 ssh 원격 접속  
_- 모두 다른 커널에서 동작, 드론 간의 정보 공유 불가_

### 설계한 시스템  
* 한 곳에서 모든 드론의 정보 취합 가능  
* 드론의 자동화 시스템  
_ex. 드론1이 문제 식별하면, 나머지 드론이 드론1 주변으로 작전 가능_

# UAS (Unmmaned Aerial System)  
## Environment
### Intel Aero Ready-to-Fly(RTF) Drone  
* 보드에 UbuntuOS 구축  
### QGroundControl  
* 드론의 상태를 확인하고 제어하기 위한 오픈소스 GUI SGCS 프로그램  
### MAVSDK  
* MAVLink 메시지 교환을 위한 라이브러리  
* MAVSDK-Python 사용  
## Socket Communication
### Socket Programming
* GCS  
_- Server_  
* Multiple Drones  
_- Multi-Client_