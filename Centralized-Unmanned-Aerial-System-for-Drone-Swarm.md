# Motivation
### 기존 시스템  
* 오픈소스 Ground Control System(GCS) 프로그램 사용  
_ex. QGroundControl, MissionPlanner, ..._  
* 각각의 드론에 ssh 원격 접속  
_모두 다른 커널에서 동작, 드론 간의 정보 공유 불가_

### 설계한 시스템  
* 한 곳에서 모든 드론의 정보 취합 가능  
_군 작전, 재해 진압 등에 사용 (드론1이 문제 식별하면, 나머지 드론이 드론1 주변으로 작전 시작)_


# Environment
## Intel Aero Ready-to-Fly(RTF) Drone
## QGroundControl
## Socket Communication
## MAVSDK
