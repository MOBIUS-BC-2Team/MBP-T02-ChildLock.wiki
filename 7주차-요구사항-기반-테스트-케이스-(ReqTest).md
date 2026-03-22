[안내] AI 에이전트(ReqTest.md)를 활용하여 도출한 UC-01, UC-02, UC-03, UC-05 기능 테스트 케이스 엑셀 파일입니다.
⬇️ 아래 링크를 클릭하여 엑셀 파일을 다운로드하세요.
[MBP-T02-ChildLock-TestCase.xlsx](https://github.com/user-attachments/files/26163556/MBP-T02-ChildLock-TestCase.xlsx)


<html>
<body>
<!--StartFragment--><html><head></head><body>
Test Case ID | Test Object | Precondition | Input Data | Expected Output | Test Technique | Remarks
-- | -- | -- | -- | -- | -- | --
TC_UC01_001 | 정상 작동 (차일드 락 켜기) | ACC ON, 차량 정차, 사고/전원상실 없음, 현재 OFF | toggleRequest = truevehicleSpeed = 0currentChildLockState = OFFapplyResult = Success | setChildLockCommand = ONupdatedChildLockState = ONdisplayMessage = 상태 갱신 표시 | Equivalence Partitioning | 모든 사전 조건을 만족할 때 정상적으로 차일드 락 설정
TC_UC01_002 | 주행 중 조작 방지 | ACC ON, 주행 중 | toggleRequest = truevehicleSpeed = 1 | keepCurrentState = truedisplayMessage = "정차 후 변경 가능" | Boundary Value Analysis | 속도가 0을 초과하는 최소 경계값(1)에서 즉시 거부 로직 작동 확인
TC_UC01_003 | 충돌 감지 시 강제 OFF 우선 | ACC ON, 차량 정차, 충돌 발생 | toggleRequest = trueisCrashDetected = true | keepCurrentState = truedisplayMessage = "사고 감지: 설정 변경 불가 (강제 OFF 우선)" | Error Guessing | 설계도 명시 사항: 사고 감지 시 사용자 조작보다 안전(강제 해제)을 최우선
TC_UC01_004 | 전원 불안정 시 조작 방지 | ACC ON, 차량 정차, 전원 불안정 | toggleRequest = trueisCrashDetected = falseisPowerLoss = true | keepCurrentState = truedisplayMessage = "전원 불안정: 설정 변경 불가" | Error Guessing | 설계도 명시 사항: 전원 상실 시 로직 중단
TC_UC01_005 | 하차 위험 시(SEA Risk) OFF 취소 | 차량 정차, 하차 위험 감지, 현재 ON, 재확인 안 함 | seaStatus = RisktargetChildLockState = OFFdriverReconfirm = false | keepCurrentState = truedisplayMessage = "후방 접근 감지. 재조작 시 해제" | Equivalence Partitioning | 하차 안전 보조(SEA)와 연계하여 1차 조작 시 경고만 띄우고 상태 유지
TC_UC01_006 | 하차 위험 시(SEA Risk) OFF 강행 | 차량 정차, 하차 위험 감지, 현재 ON, 재확인(강행) | seaStatus = RisktargetChildLockState = OFFdriverReconfirm = trueapplyResult = Success | setChildLockCommand = OFFupdatedChildLockState = OFF | Equivalence Partitioning | 위험 상황 경고 후 운전자가 재조작(Reconfirm) 시 의도를 존중하여 해제
TC_UC01_007 | ECU/액추에이터 설정 실패 (Fail) | 모든 사전 조건 통과, 제어 명령 전송 후 | applyResult = Fail | keepCurrentState = truedisplayMessage = "설정 실패 (도어 장치 오류)" | Error Guessing | 하드웨어 기계적 결함 발생 시 예외 처리
TC_UC01_008 | ECU/액추에이터 응답 없음 (Timeout) | 모든 사전 조건 통과, 제어 명령 전송 후 | applyResult = Timeout | keepCurrentState = truefaultStatus = 통신 장애 기록displayMessage = "도어 응답 없음 설정 실패" | Error Guessing | CAN 통신 지연 및 단절 발생 시 예외 처리

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Test Case ID | Test Object | Precondition | Input Data | Expected Output | Test Technique | Remarks
-- | -- | -- | -- | -- | -- | --
TC_UC02_001 | 정상 개방 (차일드락 OFF) | 차량 정차, 모든 시스템 정상, 차일드락 OFF | isHandlePulled = trueisSafetyValid = trueisLatchSensorError = falseisECUError = falseisPowerError = falseisChildLockActive = false | doorOpenStatus = 도어 개방 | Equivalence Partitioning | 모든 안전/시스템 조건이 충족되고 차일드 락이 꺼져 있을 때 정상 개방 확인
TC_UC02_002 | 개방 차단 (차일드락 ON) | 차량 정차, 모든 시스템 정상, 차일드락 ON | isHandlePulled = trueisSafetyValid = trueisLatchSensorError = falseisECUError = falseisPowerError = falseisChildLockActive = true | doorOpenStatus = 도어 차단 | Equivalence Partitioning | 차일드 락 본연의 기능: 락 활성화 시 내부 개방 시도 차단
TC_UC02_003 | 안전 조건 미충족 차단 | 주행 중이거나 도어 잠금 상태 등 안전 조건 위배 | isHandlePulled = trueisSafetyValid = false | doorOpenStatus = 도어 차단 | Equivalence Partitioning | 기본 안전 조건 미충족 시 가장 먼저 개방 차단 로직 작동
TC_UC02_004 | 도어 래치 센서 고장 | 센서 단선/단락 등 물리적 오류 발생 | isHandlePulled = trueisSafetyValid = trueisLatchSensorError = true | Display = "도어 래치 센서 오류, 도어 개방 불가"doorOpenStatus = 도어 차단 | Error Guessing | 하드웨어 센서 에러 시 Fail-Safe(개방 차단) 및 사용자 알림 확인
TC_UC02_005 | ECU 제어기 오류 | ECU 통신 불량 또는 내부 연산 오류 발생 | isHandlePulled = trueisSafetyValid = trueisLatchSensorError = falseisECUError = true | Display = "ECU 오류, 도어 개방 불가"doorOpenStatus = 도어 차단 | Error Guessing | 제어기(두뇌) 에러 시 Fail-Safe(개방 차단) 및 사용자 알림 확인
TC_UC02_006 | 차량 전원 불안정 | 배터리 전압 강하 등 전원 이상 감지 | isHandlePulled = trueisSafetyValid = trueisLatchSensorError = falseisECUError = falseisPowerError = true | Display = "차량 전원 불안정, 도어 개방 불가"doorOpenStatus = 도어 차단 | Error Guessing | 전원 부족으로 인한 오작동 방지를 위해 개방 차단 및 사용자 알림 확인
TC_UC02_007 | 미조작 상태 대기 | 탑승자가 손잡이를 당기지 않은 상태 | isHandlePulled = false | 도어 개방/차단 로직 미실행 (상태 유지) | Boundary Value Analysis | [AI Suggestion] 조작이 없을 때는 시스템이 불필요하게 동작하지 않음을 확인

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Test Case ID | Test Object | Precondition | Input Data | Expected Output | Test Technique | Remarks
-- | -- | -- | -- | -- | -- | --
TC_UC03_001 | 하차 보조 기본 상태 (잠금 해제 요청 없음) | 차량 정차 상태, 센서 정상 작동 | unlock_request = falseradar_object_speed = 10.0radar_status = NORMAL | door_cmd = MAINTAIN_LOCKhmi_cmd = WARNING_OFF | Equivalence Partitioning | 하차 요청이 없을 때는 위험 객체가 있어도 기본 잠금 상태 유지 및 경고 미발생
TC_UC03_002 | 정상 하차 (안전 상태) | 차량 정차 상태, 센서 정상 작동 | unlock_request = trueradar_object_speed = 3.5radar_status = NORMAL | door_cmd = RELEASE_LOCKhmi_cmd = WARNING_OFF | Equivalence Partitioning | 6km/h 미만의 안전한 속도일 때 정상적으로 잠금 해제 허용
TC_UC03_003 | 위험 감지 (일반적인 접근 차량) | 차량 정차 상태, 센서 정상 작동 | unlock_request = trueradar_object_speed = 15.0radar_status = NORMAL | door_cmd = MAINTAIN_LOCKhmi_cmd = WARNING_ON | Equivalence Partitioning | 6km/h 이상의 속도로 접근하는 차량 감지 시 잠금 유지 및 경고 발생
TC_UC03_004 | 위험 속도 하한 경계 (안전) | 차량 정차 상태, 센서 정상 작동 | unlock_request = trueradar_object_speed = 5.9radar_status = NORMAL | door_cmd = RELEASE_LOCKhmi_cmd = WARNING_OFF | Boundary Value Analysis | 위험 기준(6.0)의 바로 아래 경계값 (안전 처리)
TC_UC03_005 | 위험 속도 기준 경계 (위험) | 차량 정차 상태, 센서 정상 작동 | unlock_request = trueradar_object_speed = 6.0radar_status = NORMAL | door_cmd = MAINTAIN_LOCKhmi_cmd = WARNING_ON | Boundary Value Analysis | 위험 기준(6.0)과 정확히 일치하는 경계값 (위험 처리)
TC_UC03_006 | 위험 속도 상한 경계 (위험) | 차량 정차 상태, 센서 정상 작동 | unlock_request = trueradar_object_speed = 6.1radar_status = NORMAL | door_cmd = MAINTAIN_LOCKhmi_cmd = WARNING_ON | Boundary Value Analysis | 위험 기준(6.0)을 살짝 초과하는 경계값 (위험 처리)
TC_UC03_007 | 센서 통신 단절 (Timeout) | 차량 정차 상태, 하차 시도 중 센서 응답 없음 | unlock_request = trueradar_object_speed = 0.0radar_status = TIMEOUT | door_cmd = MAINTAIN_LOCKhmi_cmd = ERROR_POPUP | Error Guessing | FMEA 대응: 통신 지연 시 Fail-Safe 로직 작동하여 강제 잠금 및 에러 팝업
TC_UC03_008 | 센서 기계적 오류 (Error) | 차량 정차 상태, 센서 하드웨어 에러 발생 | unlock_request = trueradar_object_speed = 20.0radar_status = ERROR | door_cmd = MAINTAIN_LOCKhmi_cmd = ERROR_POPUP | Error Guessing | FMEA 대응: 센서 고장 시 Fail-Safe 로직 작동하여 강제 잠금 및 에러 팝업
TC_UC03_009 | 비정상 속도값 입력 | 차량 정차 상태, 센서 정상 작동이나 노이즈 발생 | unlock_request = trueradar_object_speed = -5.0radar_status = NORMAL | door_cmd = MAINTAIN_LOCKhmi_cmd = ERROR_POPUP | Error Guessing | [AI Suggestion] 레이더에서 음수(후진 혹은 오류값) 속도가 들어올 경우의 예외 처리 (Fail-Safe 처리 권장)

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Test Case ID | Test Object | Precondition | Input Data | Expected Output | Test Technique | Remarks
-- | -- | -- | -- | -- | -- | --
TC_UC05_001 | 정상 전원 하차 (도어 열림) | 메인 배터리 정상 작동 상태 | detectRearDoorHandlePull = trueisMainPowerAvailable = true | releaseDoorLatch = 정상 작동 (도어 열림) | Equivalence Partitioning | 일반적인 메인 전원 상태에서의 도어 개방 동작 확인
TC_UC05_002 | 메인 전원 상실 시 예비 전원 동작 | 메인 배터리 방전/단선, 예비 배터리 정상 | detectRearDoorHandlePull = trueisMainPowerAvailable = falseisBackupPowerAvailable = true | 예비 전원 공급됨 $\rightarrow$ 비상 절차 안내 HMI 출력 $\rightarrow$ 기계식 비상 개방 레버 조작 $\rightarrow$ 도어 열림 | Error Guessing | FMEA 대응: 메인 전원 고장 시 예비 전원을 이용한 탑승자 비상 탈출 안내 정상 작동 확인
TC_UC05_003 | 전체 전원 상실 시 최후 탈출 | 메인 및 예비 배터리 모두 방전/단선 | detectRearDoorHandlePull = trueisMainPowerAvailable = falseisBackupPowerAvailable = false | 비상 절차 안내 불가 $\rightarrow$ 기계식 비상 개방 레버 조작 $\rightarrow$ 도어 열림 | Error Guessing | FMEA 대응: 최악의 상황(전체 전원 상실)에서도 전자적 제어 없이 기계적 탈출이 보장되는지 확인
TC_UC05_004 | 미조작 상태 대기 | 차량 정차, 모든 전원 정상 | detectRearDoorHandlePull = false | 도어 개방 및 비상 절차 로직 미실행 (상태 유지) | Equivalence Partitioning | [AI Suggestion] 손잡이 조작이 발생하지 않았을 때는 불필요한 전원 상태 체크나 개방 로직이 실행되지 않음을 확인

</body></html><!--EndFragment-->
</body>
</html>

