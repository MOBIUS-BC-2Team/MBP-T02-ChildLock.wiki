## UC-3 controlRearPassengerDoor
후석 탑승자가 내부 손잡이를 당겨 도어 개방을 시도하면, 시스템은 차일드 락 및 차량 상태를 확인하여 개방을 허용하거나 차단하는 기능  

### 함수 구성
---
#### 입력값
|Function|Description|
|--|--|
|isHandlePulled|내부 도어 손잡이 입력|
|isSafetyValid|차량 안전 조건 충족 여부|
|isLatchSensorError|도어 래치 센서 이상 여부|
|isECUError|ECU 오류 여부|
|isPowerError|차량 전원 불안정 여부|
|isChildLockActive|전자식 차일드락 시스템 상태|

#### 출력값
|Function|Description|
|--|--|
|doorOpenStatus|도어 개방 상태|

### FlowChart
<img width="517" height="1393" alt="image" src="https://github.com/user-attachments/assets/09296303-fafc-48bf-a643-17234a8e0a97" />



## UC-5 emergencyGuidanceIfPowerLoss
차량의 메인 배터리가 방전되거나 전원이 상실된 상황에서도 후석 탑승자가 차량 내부에 고립되지 않도록 비상 개방 절차를 안내하는 것을 목적으로 하는 기능

### 함수 구성
---
#### 입력값
|Function|Description|
|--|--|
|detectRearDoorHandelPull|차량 내부 손잡이 조작 감지|
|isMainPowerAvailable|메인 전원 사용 가능 여부|
|isBackupPowerAvailable|예비 전원 사용 가능 여부|

#### 출력값
|Function|Description|
|--|--|
|releaseDoorLatch|도어 래치 잠금 해제|

### FlowChart
<img width="720" height="1107" alt="image" src="https://github.com/user-attachments/assets/4eac7d1d-32ae-4344-ac2d-4e12b0018557" />
