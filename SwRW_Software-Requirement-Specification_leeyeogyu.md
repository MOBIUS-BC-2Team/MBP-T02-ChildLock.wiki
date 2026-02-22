## 🎯 시스템 통합 Usecase Diagram
전자식 차일드 락 시스템의 전체 기능(UC01~UC05)과 외부 시스템(센서, 제어기) 간의 상호작용을 정의한 최상위 유스케이스 다이어그램입니다.

https://github.com/MOBIUS-BC-2Team/MBP-T02-ChildLock/blob/main/doc/uml_diagram/USECASE_DIAGRAM.png?raw=true



## UC-03. 정차 후 하차 시 SEA 위험 감지 및 잠금 유지 (Safe Exit Assist)
작성자: 이여규

### 1. 개요 (Description)
차량이 정차하여 탑승자가 하차를 시도(잠금 해제)할 때, 후측방에서 접근하는 차량이 감지되면 ECU가 이를 위험 상황으로 판단하여 도어 잠금을 해제하지 않고 경고를 발생시키는 시나리오이다.

### 2. 액터 (Actors)
* Primary Actor: 운전자 (Driver)
* System Actor:
    * 후측방 레이더 센서 (Radar Sensor)
    * ECU (Electronic Control Unit)
    * 도어 래치 액추에이터 (Door Latch Actuator)
    * 클러스터/스피커 (HMI)

### 3. 사전 조건 (Pre-conditions)
* 차량의 시동이 켜져 있거나(IG ON) 전원 인가 상태여야 한다.
* 차량 속도가 0km/h (정차 상태)여야 한다.
* 전자식 차일드 락이 '잠금(Lock)' 상태여야 한다.

### 4. 트리거 (Trigger)
* 후측방에서 차량이 접근하는 도중(External Event), 운전자가 '차일드 락 해제' 버튼을 누른다.

### 5. 기본 흐름 (Basic Flow)
1. [Sensor] 후측방 레이더가 접근하는 물체를 감지하고, 상대 속도(6km/h 이상)를 ECU로 전송한다.
2. [Driver] 운전자가 하차를 위해 '잠금 해제' 버튼을 누른다.
3. [ECU] 운전자의 해제 요청을 수신한다.
4. [ECU] 위험 상태(Risk Detected)로 판단하여, 해제 요청을 거부하고 잠금 상태 유지 명령을 내린다.
5. [System] 도어 래치는 '잠금(Locked)' 상태를 유지한다.
6. [HMI] 클러스터에 "주변 확인 후 하차하십시오" 경고 메시지와 알림음을 송출한다.

### 6. 사후 조건 (Post-conditions)
* 뒷좌석 도어는 여전히 열리지 않는 '잠금' 상태여야 한다.

### 7. 시퀀스 다이어그램 (Sequence Diagram)
https://github.com/MOBIUS-BC-2Team/MBP-T02-ChildLock/blob/main/doc/uml_diagram/UC03_Sequence_Diagram_%EC%9D%B4%EC%97%AC%EA%B7%9C.png?raw=true