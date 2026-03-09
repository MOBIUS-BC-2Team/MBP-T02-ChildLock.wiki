## UC-1 ChildLockSystem_OnOFF

### 함수 구성
---
#### 입력값

| 입력값 | 설명 |
|---|---|
| `doorId` | 대상 도어 식별자 (`RL` / `RR`) |
| `toggleRequest` | 운전자의 차일드 락 변경 요청 |
| `accState` | ACC 상태 (`ON` / `OFF`) |
| `vehicleSpeed` | 차량 속도 |
| `isCrashDetected` | 충돌 감지 여부 |
| `isPowerLoss` | 전원 불안정 또는 전원 손실 여부 |
| `seaStatus` | 후방 접근 감지 상태 (`Safe` / `Risk`) |
| `currentChildLockState` | 현재 차일드 락 상태 |
| `driverReconfirm` | 위험 경고 후 운전자 재확인 여부 |
| `applyResult` | 도어 ECU/Actuator 적용 결과 (`Success` / `Fail` / `Timeout`) |

#### 출력값

| 출력값 | 설명 |
|---|---|
| `targetChildLockState` | 변경 대상 차일드 락 상태 (`ON` / `OFF`) |
| `setChildLockCommand` | 도어 ECU로 전달되는 차일드 락 설정 명령 |
| `updatedChildLockState` | 최종 반영된 차일드 락 상태 |
| `displayMessage` | HMI에 표시되는 안내/경고/실패 메시지 |
| `statusUpdate` | 디스플레이로 전달되는 상태 갱신 정보 |
| `keepCurrentState` | 조건 미충족, 취소, 실패 시 기존 상태 유지 여부 |
| `faultStatus` | 도어 장치 오류 또는 응답 없음 등의 예외 상태 정보 |

### FlowChart
<img width="720" height="1107" alt="image" src= "https://github.com/MOBIUS-BC-2Team/MBP-T02-ChildLock/blob/main/doc/uml_diagram/UC01_Flowchart.png" />

## UC-2 controlRearPassengerDoor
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


## UC-3 safeExitAssist
차량이 정차한 상태에서 탑승자가 하차를 시도할 때, 후측방에서 접근하는 위험 요소인 시속 6km 이상을 감지하거나 센서 오류가 발생한 경우, 도어 잠금을 강제로 유지하여 사고를 예방하는 것을 목적으로 하는 기능

### 함수 구성
---
#### 입력값
|Function|Description|
|--|--|
|detectUnlockRequest|탑승자의 도어 잠금 해제 요청 감지|
|getRadarObjectSpeed|후측방 접근 객체의 속도 데이터 수신|
|checkRadarStatus|레이더 센서 통신 상태 및 정상 작동 여부 확인|

#### 출력값
|Function|Description|
|--|--|
|controlDoorLatch|도어 래치 잠금 유지 또는 해제 제어 명령|
|triggerHMIWarning|클러스터 및 스피커 경고 알림 및 에러 팝업 출력|

### FlowChart
<img width="720" height="1107" alt="image" src="https://github.com/MOBIUS-BC-2Team/MBP-T02-ChildLock/blob/main/doc/uml_diagram/UC03_FlowChart.png?raw=true" />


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
