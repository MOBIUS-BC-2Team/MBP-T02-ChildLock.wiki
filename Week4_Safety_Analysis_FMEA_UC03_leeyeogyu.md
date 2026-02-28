## [4주차 안전 분석] UC-03. 정차 후 하차 시 SEA 위험 감지 및 잠금 유지
작성자: 이여규 

### 1. 고장 모드(Failure Mode) 식별 및 대응 방안
ISO 26262 기능 안전 표준에 따라, UC-03 기능 수행 중 발생할 수 있는 센서 고장 상황을 분석하고 Fail-Safe 로직을 설계했습니다.

* 위험 시나리오: 상황 B (하차 시 후측방 자전거/차량 접근 중 센서 통신이 끊기거나 고장 난 경우)
* Failure Mode (고장 유형): 기능 손실 (Loss of Function) - 센서 응답 없음 (Timeout)
* 대응 방안 (Safety Design): 통신 오류 발생 시 ECU는 주변 위험을 판단할 수 없으므로, 하차 사고 방지를 위해 강제로 잠금 상태(Safe State)를 유지하고 클러스터에 에러 팝업을 표시함.

### 2. 고장 대응 예외 흐름 (Alternative Flow) 정의
기존 정상 작동 시나리오(Basic Flow)에 더하여, 센서 고장 시 시스템이 안전하게 대처하는 예외 흐름을 새롭게 정의했습니다.

* [FMEA-기능 손실] 레이더 센서 고장 및 통신 단절: 하차 시도 중 후측방 레이더 센서의 응답이 없거나 에러 코드가 수신되는 경우, ECU는 주변 안전을 보장할 수 없다고 판단한다. 시스템은 사고 방지를 위한 Fail-Safe 설계에 따라 도어 잠금 상태(Safe State)를 강제로 유지하며, HMI를 통해 "SEA 시스템 점검이 필요합니다"라는 에러 경고를 발생시킨다.

### 3. FMEA 반영 Sequence Diagram
센서 오류 상황(Failure Mode) 발생 시, 시스템이 안전 상태로 전이되는 Alternative Flow를 포함하여 시퀀스 다이어그램을 새롭게 업데이트했습니다.

![UC03 FMEA 시퀀스 다이어그램](여기에_복사한_UC03_FMEA_이미지주소_붙여넣기)

### 3. FMEA 반영 Sequence Diagram
센서 오류 상황(Failure Mode) 발생 시, 시스템이 안전 상태로 전이되는 Alternative Flow를 포함하여 시퀀스 다이어그램을 업데이트했습니다.

https://github.com/MOBIUS-BC-2Team/MBP-T02-ChildLock/blob/main/doc/uml_diagram/UC03_FMEA_Sequence_%EC%9D%B4%EC%97%AC%EA%B7%9C.png?raw=true