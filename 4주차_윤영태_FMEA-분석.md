|UC-5|전원상실 시 비상 개방 절차 안내|
|--|--|
|Primary Actor|후석 탑승자|
|PreCondition|1. 차량의 메인 배터리가 방전되었거나 전원이 차단된 상태이다 <br>2. 전자식 차일드 락 시스템이 On 상태일 수 있다 <br>3. 차량이 정지 상태이다|
|Trigger|후석 탑승자가 기계식 비상 해제 장치를 조작한다|
|Main Success Scenario|1. 후석 탑승자가 내부 도어 핸들을 당긴다 <br>2. ECU가 전자식 차일드 락 시스템 상태를 확인한다 <br>3. Power Module이 메인 전원 상실 상태임을 전달한다 <br>4. ECU는 Backup Power Unit에 예비 전원 공급을 요청한다 <br>5. HUD는 후석 탑승자에게 비상개방 절차를 안내한다 <br>6. 후석 탑승자는 안내에 따라 도어를 열고 탈출한다|
|Alternative Flow|1. ECU가 Backup Power Unit 상태를 확인한다 <br>2. 예비 전원이 부족하다는 응답을 수신한다 <br>3. 비상 개방 조작 레버에 LED로 안내가 가능하다면 안내한다|
|Major Failure Mode|1. Backup Power 미공급 (기능 손실) <br>2. 기계식 해제 장치 고장 (기능 손실) <br>3. 안내 메세지 미표시 오류 (부분 기능)|
|Safety Design|1. Backup Power 미공급 <br>- Super Capacitor 상태 주기적 Self Test 및 Feedback <br>2. 기계식 해제 장치 고장 <br>- 전자 시스템과 완전 독립하여 설계 <br>- 구조적 Fail-Safe 보장 <br>3. 안내 메세지 미표시 오류 <br>- LED 기반 안내 추가 <br>- 가능하다면 음향 안내 추가