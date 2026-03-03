# 1. 시스템 개요  
전자식 차일드 락 시스템은 후석 도어의 개방 제어를 전자적으로 수행하며, 정상 주행, 정차, 위험 감지(SEA), 전원 상실 등 다양한 차량 상태에서 안전하고 일관된 도어 제어 동작을 보장한다.

# 2. Use Case Diagram / Description

## Usecase Diagram
<img width="812" height="602" alt="image" src="https://github.com/user-attachments/assets/2a5a5177-ceca-462c-b058-a8f5b42ad4dd" />

## State Diagram
<img width="630" height="226" alt="image" src="https://github.com/user-attachments/assets/a3ef1731-541e-4ed1-8f5a-f1f460ac0612" />



## UC-1. Set Electronic Child Lock On/Off  

### Sequence Diagram
<img width="942" height="1512" alt="image" src="https://github.com/user-attachments/assets/11cd2f10-61c6-4f9b-a245-67d534cb3e93" />


### Trigger  
운전자가 운전석 **HMI(Human Machine Interface)** 에서 **좌측 후석(RL)** 또는 **우측 후석(RR)** 차일드락 **토글 버튼(또는 터치 메뉴)** 을 조작한다.  

### Preconditions  
- 차량 상태가 **ACC 이상(IGN ≥ ACC)** 이고 시스템이 정상 동작 가능한 상태  
- 차량 속도 **Speed = 0 (정차 상태)** *(주행 중 변경 불가)*  
- 현재 **Crash 상태가 아님**  
- 현재 **전원상실(PowerLoss) 상태가 아님**  

### Postconditions
  
#### 성공 시  
- 선택된 도어의 차일드락 상태가 **ON ↔ OFF** 로 변경된다.  
- 상태 표시(**LED / HMI / 디스플레이**)가 갱신된다.  

#### 실패 시  
- 차일드락 상태는 변경되지 않는다.  
- 사용자에게 실패 사유가 표시된다.  
  - **주행 중(Speed > 0)**: “정차 후 변경 가능” → **Reject**  
  - **SEA 감지 중 OFF 요청**: 후방 접근 감지 경고 후 재확인 → **Pending** *(동일 도어 재조작 시 수행)*  
  - **Crash/PowerLoss 상태**: ChildLock **강제 OFF** + 설정 변경 불가 → **Reject**  

### Main Success Scenario  
1. 운전자가 HMI에서 **좌측 후석 또는 우측 후석** 차일드락 토글을 조작한다.  
2. HMI는 입력을 수신하고, **선택된 도어 및 요청**을 포함한 이벤트를 생성한다.  
3. HMI → BCM/Controller로 입력된 요청을 전송한다.  
4. BCM/Controller는 요청 수신 후, 조건(Preconditions) 검증을 수행한다.  
5. BCM/Controller → SEA Module에 현재 SEA 위험 상태를 조회한다.  
6. SEA Module → BCM/Controller로 SEA 상태(**위험 아님**)를 반환한다.  
7. BCM/Controller는 대상 도어의 차일드락 상태를 읽고, 변경 목표 상태를 결정한다.  
8. BCM/Controller → Door ECU/Actuator로 설정 명령을 전송한다.  
9. Door ECU/Actuator는 명령을 수행하고, 적용 결과를 BCM/Controller에 응답한다.  
10. BCM/Controller는 응답을 바탕으로 시스템 내부 상태를 갱신한다.  
11. BCM/Controller → HMI/LED/Display로 갱신된 상태에 대한 메시지를 전송한다.  
12. HMI/LED/Display 표시가 갱신되어 운전자에게 결과를 보여준다.

### Alternative Scenario

#### A1. 주행 중 변경 요청(Speed > 0) → 변경 거부
- **Branch Point:** MSS-4  
1. BCM/Controller가 차량 속도를 확인한 결과 **Speed > 0**임을 감지한다.  
2. BCM/Controller는 요청을 거부하고 차일드락 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 거부 사유 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

#### A2. SEA 위험 감지 상태에서 차일드락 OFF 요청 → 경고/재확인 후 진행
- **Branch Point:** MSS-6  
1. SEA Module → BCM/Controller의 반환 결과가 “**위험**”을 반환한다.  
2. BCM/Controller는 즉시 상태 변경을 수행하지 않고 **경고/재확인 절차**로 전환한다.  
3. BCM/Controller → HMI/LED/Display로 경고 메시지를 전송한다.  
4. HMI는 경고를 표시하고 운전자의 재입력을 대기한다.  
5. 운전자가 동일 도어에 대해 **OFF 토글을 재조작(Confirm)** 한다.  
6. HMI → BCM/Controller로 운전자의 입력을 전송한다.  
7. BCM/Controller는 요청 수신 후 조건 검증을 수행한다.  
8. 이후 흐름은 **MSS-8 ~ MSS-12** 와 동일하게 진행한다.

#### A3. Crash 상태에서의 요청 발생 → 변경 불가
- **Branch Point:** MSS-4  
1. BCM/Controller가 **Crash 상태**를 감지한다.  
2. BCM/Controller는 요청을 거부하고 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 변경 불가 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

#### A4. 전원상실(PowerLoss) 상태에서의 요청 발생 → 변경 불가
- **Branch Point:** MSS-4  
1. BCM/Controller가 **PowerLoss 상태**를 감지한다.  
2. BCM/Controller는 요청을 거부하고 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 변경 불가 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

### Exception Scenario

#### E1. Door ECU/Actuator가 실패 응답(success=false) → 변경 실패 처리
- **Branch Point:** MSS-9  
1. Door ECU/Actuator는 명령을 수행했으나 실패하여 **success=false** 응답을 반환한다.  
2. BCM/Controller는 요청을 실패로 처리하고 차일드락 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 실패 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

#### E2. Door ECU/Actuator 응답 타임아웃 → 변경 실패 처리
- **Branch Point:** MSS-9  
1. 일정 시간 내에 Door ECU/Actuator 응답이 BCM/Controller에 도착하지 않는다.  
2. BCM/Controller는 요청을 실패로 처리하고 차일드락 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 실패 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.


## UC-2. 후석 도어 개방 제어

### Sequence Diagram
<img width="788" height="1853" alt="UC02_FMEA_Sequence_Diagram" src="https://github.com/user-attachments/assets/b47e6ee6-fcd7-4a26-ae0f-81ceb173f896" />

### Trigger  
후석 탑승자가 내부 도어 손잡이를 당긴다.  

### Preconditions  
- 차량 전원이 ON 또는 ACC 상태이다.  
- 후석 도어가 닫혀있고 래치가 체결되어 있다.  
- 도어 제어 시스템이 정상 동작 가능하다. (센서, 래치, 통신 오류 없음)  
- 전자식 차일드 락 시스템이 정상 동작 가능하며 전자식 차일드 락 상태가 설정되어 있다.  

### Postconditions
- ON → 도어 차단  
- OFF → 도어 개방 가능  

### Main Success Scenario
1. 손잡이 입력 신호를 감지한다.  
2. ECU가 차량 및 도어의 안전 조건을 확인한다.  
3. ECU가 전자식 차일드 락 시스템 상태를 확인한다.  
4. ECU는 전자식 차일드 락 시스템 설정 상태에 따라 래치 해제 여부를 결정한다.  
5. 시스템은 설정 상태(ON=차단, OFF=허용)에 맞게 동작을 수행한다.  

### Exception Scenario
1. ECU 오류가 발생한 경우  
2. 도어 래치/센서에 이상이 있는 경우  
3. 에어백 전개 되는 경우  
4. 전원 OFF 또는 전원 상실되는 경우

### FMEA 기반 위험 분석
#### 식별된 주요 Failure Mode
|Failure Mode|영향|위험도|
|--|--|--|
|기능 손실 - 도어 래치 센서 이상|도어가 잠기지 않아 도어 열림 사고 위험|High|
|기능 손실 - ECU 오류|도어 잠금 상태를 확인할 수 없어 도어가 열리거나 열리지 않을 수 있음|Meduim|
|간헐적 기능 - 차량 전원 불안정|전원 공급 문제로 차일드 락이 켜져 있으나, 도어가 잠기지 않았을 수 있음|Medium|
#### 위험 완화 전략
1. 도어 래치 센서 이상
    - ECU가 래치 센서 신호를 감지
    - 이상 발생 시 경고 및 개방 명령 무시 로직 추가
2. ECU 오류
    - ECU가 내부 진단 로직으로 오류를 감지 후 이상 시 개방 명령 무시 로직 추가
    - ECU 재부팅/초기화 후 정상 동작 복구
3. 차량 전원 불안정
    - 시스템은 자동으로 안전 모드로 전환되어 도어 개방을 차단
    - 전원 복구 후 자동으로 초기화되어 정상 상태로 복구


## UC-3. 정차 후 하차 시 SEA 위험 감지 및 잠금 유지

### Sequence Diagram
<img width="1038" height="616" alt="image" src="https://github.com/user-attachments/assets/c74488ef-b223-40b2-8ef1-d262ffeb78de" />


### Trigger
후측방에서 차량이 접근하는 도중, 운전자가 '차일드 락 해제' 버튼을 누른다.  

### Preconditions  
- 차량의 시동이 켜져 있거나 전원 인가 상태여야 한다.  
- 차량 속도가 0km/h(정차 상태)여야 한다.  
- 전자식 차일드 락이 **잠금(Lock)** 상태여야 한다.  

### Postconditions
- 뒷좌석 도어는 여전히 열리지 않는 **잠금** 상태여야 한다.

### Main Success Scenario
1. [Sensor] 후측방 레이더가 접근하는 물체를 감지하고, 상대 속도(6km/h 이상)를 ECU로 전송한다.
2. [Driver] 운전자가 하차를 위해 '잠금 해제' 버튼을 누른다.
3. [ECU] 운전자의 해제 요청을 수신한다.
4. [ECU] 위험 상태(Risk Detected)로 판단하여, 해제 요청을 거부하고 잠금 상태 유지 명령을 내린다.
5. [System] 도어 래치는 '잠금(Locked)' 상태를 유지한다.
6. [HMI] 클러스터에 "주변 확인 후 하차하십시오" 경고 메시지와 알림음을 송출한다.

### FMEA 기반 위험 분석
#### 식별된 주요 Failure Mode
|Failure Mode|영향|위험도|
|--|--|--|
|기능 손실 - 센서 응답 없음|하차 시 사고 위험|High|
#### 위험 완화 전략
1. 센서 응답 없음
    - 후측방 레이더 센서의 응답 없음
    - ECU가 도어 잠금 상태 강제 유지
    - HMI를 통해 시스템 점검 필요 안내 메세지 표시


## UC-5. 전원 상실 시 비상 개방 절차 안내

### Sequence Diagram
<img width="900" height="719" alt="UC05_Sequencec_Diagram_add_FMEA" src="https://github.com/user-attachments/assets/dba995a4-1f55-4ce6-95f8-c1e9915aa225" />


### Trigger
후석 탑승자가 기계식 비상 해제 장치를 조작한다.

### Preconditions
- 차량의 메인 배터리가 방전되었거나 전원이 차단된 상태이다.  
- 전자식 차일드 락 시스템이 On 상태일 수 있다.  
- 차량이 정지 상태이다.

### Postconditions
- 후석 탑승자는 안내에 따라 도어를 열고 탈출한다.

### Main Success Scenario
1. 후석 탑승자가 내부 도어 핸들을 당긴다.  
2. ECU가 전자식 차일드 락 시스템 상태를 확인한다.  
3. Power Module이 메인 전원 상실 상태임을 전달한다.  
4. ECU는 Backup Power Unit에 예비 전원 공급을 요청한다.  
5. HUD는 후석 탑승자에게 비상개방 절차를 안내한다.  
6. 후석 탑승자는 안내에 따라 도어를 열고 탈출한다.

### Alternative Scenario
1. ECU가 Backup Power Unit 상태를 확인한다.  
2. 예비 전원이 부족하다는 응답을 수신한다.  
3. 비상 개방 조작 레버에 LED로 안내가 가능하다면 안내한다.

### FMEA 기반 위험 분석
#### 식별된 주요 Failure Mode
|Failure Mode|영향|위험도|
|--|--|--|
|기능 손실 - Backup Power 미공급|Power 부족으로 HUD 작동 불가|High|
|기능 손실 - 기계식 해제 장치 고장|도어 잠금 해제 불가로 고립 위험|Critical|
|부분 기능 - 안내 메세지 미표시|메세지 표시 누락으로 사용자 인지 불가|Medium|
#### 위험 완화 전략
1. Backup Power 미공급
    - Super Capacitor 상태 주기적 Self Test 및 Feedback
2. 기계식 해제 장치 고장
    - 전자 시스템과 완전 독립하여 설계
    - 구조적 Fail-Safe 보장
3. 안내 메세지 미표시 오류
    - LED 기반 안내 추가
    - 가능하다면 음향 안내 추가