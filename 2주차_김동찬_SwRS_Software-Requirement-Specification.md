# Use-Case Specification

## UC-1. Set Electronic Child Lock On/Off

### Trigger
- 운전자가 운전석 **HMI(Human Machine Interface)** 에서 **좌측 후석(RL)** 또는 **우측 후석(RR)** 차일드락 **토글 버튼(또는 터치 메뉴)** 을 조작한다.

---

### Preconditions (조건)
- 차량 상태가 **ACC 이상(IGN ≥ ACC)** 이고 시스템이 정상 동작 가능한 상태
- 차량 속도 **Speed = 0 (정차 상태)** *(주행 중 변경 불가)*
- 현재 **Crash 상태가 아님**
- 현재 **전원상실(PowerLoss) 상태가 아님**

---

### Postconditions (결과)

#### 성공 시
- 선택된 도어의 차일드락 상태가 **ON ↔ OFF** 로 변경된다.
- 상태 표시(**LED / HMI / 디스플레이**)가 갱신된다.

#### 실패 시
- 차일드락 상태는 변경되지 않는다.
- 사용자에게 실패 사유가 표시된다.
  - **주행 중(Speed > 0)**: “정차 후 변경 가능” → **Reject**
  - **SEA 감지 중 OFF 요청**: 후방 접근 감지 경고 후 재확인 → **Pending** *(동일 도어 재조작 시 수행)*
  - **Crash/PowerLoss 상태**: ChildLock **강제 OFF** + 설정 변경 불가 → **Reject**

---

## Main Success Scenario (MSS)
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

---

## Alternative Scenario

### A1. 주행 중 변경 요청(Speed > 0) → 변경 거부
- **Branch Point:** MSS-4  
1. BCM/Controller가 차량 속도를 확인한 결과 **Speed > 0**임을 감지한다.  
2. BCM/Controller는 요청을 거부하고 차일드락 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 거부 사유 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

---

### A2. SEA 위험 감지 상태에서 차일드락 OFF 요청 → 경고/재확인 후 진행
- **Branch Point:** MSS-6  
1. SEA Module → BCM/Controller의 반환 결과가 “**위험**”을 반환한다.  
2. BCM/Controller는 즉시 상태 변경을 수행하지 않고 **경고/재확인 절차**로 전환한다.  
3. BCM/Controller → HMI/LED/Display로 경고 메시지를 전송한다.  
4. HMI는 경고를 표시하고 운전자의 재입력을 대기한다.  
5. 운전자가 동일 도어에 대해 **OFF 토글을 재조작(Confirm)** 한다.  
6. HMI → BCM/Controller로 운전자의 입력을 전송한다.  
7. BCM/Controller는 요청 수신 후 조건 검증을 수행한다.  
8. 이후 흐름은 **MSS-8 ~ MSS-12** 와 동일하게 진행한다.

---

### A3. Crash 상태에서의 요청 발생 → 변경 불가
- **Branch Point:** MSS-4  
1. BCM/Controller가 **Crash 상태**를 감지한다.  
2. BCM/Controller는 요청을 거부하고 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 변경 불가 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

---

### A4. 전원상실(PowerLoss) 상태에서의 요청 발생 → 변경 불가
- **Branch Point:** MSS-4  
1. BCM/Controller가 **PowerLoss 상태**를 감지한다.  
2. BCM/Controller는 요청을 거부하고 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 변경 불가 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

---

## Exception Scenario

### E1. Door ECU/Actuator가 실패 응답(success=false) → 변경 실패 처리
- **Branch Point:** MSS-9  
1. Door ECU/Actuator는 명령을 수행했으나 실패하여 **success=false** 응답을 반환한다.  
2. BCM/Controller는 요청을 실패로 처리하고 차일드락 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 실패 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.

---

### E2. Door ECU/Actuator 응답 타임아웃 → 변경 실패 처리
- **Branch Point:** MSS-9  
1. 일정 시간 내에 Door ECU/Actuator 응답이 BCM/Controller에 도착하지 않는다.  
2. BCM/Controller는 요청을 실패로 처리하고 차일드락 상태를 변경하지 않는다.  
3. BCM/Controller → HMI/LED/Display로 실패 메시지를 전송한다.  
4. HMI/LED/Display는 메시지를 표기하고 UC를 종료한다.