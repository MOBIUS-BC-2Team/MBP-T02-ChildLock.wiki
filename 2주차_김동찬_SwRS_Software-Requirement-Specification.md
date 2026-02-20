Use-Case Specification

UC - 1 
Set Electronic Child Lock On/OFF

Trigger
운전자가 운전석 HMI(Human Machine Interface) 에서 좌측 후석 차일드락, 우측 후석 차일드락 토글 버튼( or 터치 메뉴)을 조작함.

Preconditions (조건)
- 자동차가 ACC이상의 상태이고 시스템이 정상 동작 가능한 상태
- 현재 속도가 0인 정차 상태 (주행 중 불가)
- 현재 Crash 상태가 아님
- 전원상실 상태가 아님

Postconditions (결과)
*성공 시*
- 선택된 도어의 차일드락 상태가 On↔OFF로 변경됨
- 상태 표시(LED, HMI, 디스플레이)가 갱신됨
*실패 시*
- 상태는 변경되지 않음
- 사용자에게 사유가 표시됨
	· 주행 중 : “정차 후 변경 가능” → Reject
	· SEA 감지 중 OFF로 변경 요청 : 후방 접근 감지 경고 후 재확인 → Pending (한번 더 누르면 동작하도록?)
	· Crash/Powerloss 상태  : ChildLock 강제 OFF되며 설정 변경 불가
Main Success Scenario
1. 운전자가 HMI에서 좌측 후석 또는 우측 후석 차일드락 토글을 조작한다.
2. HMI는 입력을 수신하고, 선택된 도어 및 요청을 포함한 이벤트를 생성한다.
3. HMI → BCM/Controller로 입력된 요청을 전송한다.
4. BCM/Controller는 요청 수신 후, 조건(Preconditions) 검증을 수행한다.
5. BCM/Controller → SEA Module에 현재 SEA 위험 상태를 조회한다.
6. SEA Moudle → BCM/Controller 로 SEA 상태(위험 아님)를 반환한다.
7. BCM/Controller는 대상 도어의 차일드락 상태를 읽고, 변경 목표 상태를 결정한다.
8. BCM/Controller → Door ECU/Actuator로 설정 명령을 전송한다.
9. Door ECU/Actuator가 명령을 수행하고, 적용 결과를 BCU/Controller에 응답한다.
10. BCM/Controller는 응답을 바탕으로 시스템 내부 상태를 갱신한다
11. BCM/Controller → HMI/LED/Display로 갱신된 상태에 대한 메시지를 전송한다.
12. HMI/LED/Display 표시가 갱신되어 운전자에게 결과를 보여준다.

Alternative Scenario
1. 주행 중 변경 요청 (Speed > 0) → 변경 거부
Branch Point : MSS-4
1. BCM/Controller가 차량 속도를 확인한 결과 Speed > 0임을 감지한다.
2. BCM/Controller는 요청을 거부하고 차일드락 상태를 변경하지 않는다.
3. BCM/Controller → HMI/LED/Display로 거부 사유 메세지를 전송한다.
4. HMI/LED/Display는 메세지를 표기하고 UC 종료.

2. SEA 위험 감지 상태에서 차일드락 OFF 요청
Branch Point : MSS-6
1. SEA Moudle → BCM/Controller의 반환결과가 “위험”을 반환.
2. BCM/Controller는 즉시 상태 변경을 수행하지 않고 경고/재확인 절차로 전환
3. BCM/Controller → HMI/LED/Display로 경고 메세지를 전송.
4. HMI는 경고를 표시하고 운전자의 재입력을 대기
5. 운전자가 동일 도어에 대해 OFF 토글을 재조작
6. HMI → BCM/Controller로 운전자의 입력 전송.
7. BCM/Controller는 요청 수신 후 조건 검증을 수행.
8. MSS-8~12와 동일하게 진행.

3. Crash상태에서의 요청 발생 → 변경 불가
Branch Point : MSS-4
1. BCM/Controller가 Crash 상태를 감지
2. BCM/Controller가 요청을 거부하고 상태를 변경하지 않는다.
2. BCM/Controller → HMI/LED/Display로 변경 불가 메시지를 전송한다.
3. HMI/LED/Display는 메세지를 표기하고 UC 종료

4. 전원상실(PowerLoss) 상태에서의 요청 발생 → 변경 불가
Branch Point : MSS-4
1. BCM/Controller가 Powerloss 상태를 감지
2. BCM/Controller가 요청을 거부하고 상태를 변경하지 않는다.
3. BCM/Controller → HMI/LED/Display로 변경 불가 메시지를 전송한다.
3. HMI/LED/Display는 메세지를 표기하고 UC 종료

Exception Scenario
1. Door ECU/Actuator 가 실패 응답 → 변경 실패 처리
 Branch Point : MSS-9
1. Door ECU/Actuator는 명령을 수행했으나 실패하여 success=false 응답을 반환.
2. BCM/Controller는 요청을 실패로 처리하고 차일드락 상태를 변경하지 않는다.
3. BCM/Controller → HMI/LED/Display로 실패 메세지를 전송.
4. HMI/LED/Display 는 메세지를 표기하고 UC 종료.

2. Door ECU/Actuator의 응답 타임아웃 → 변경 실패 처리
Branch Point : MSS-9
1. BCM/Controller에 일정시간 내에 Door ECU/Acuator 응답이 도착하지 않음.
2. BCM/Controller는 요청을 실패로 처리하고 차일드락 상태를 변경하지 않는다.
3. BCM/Controller → HMI/LED/Display로 실패 메세지를 전송.
4. HMI/LED/Display 는 메세지를 표기하고 UC 종료.

