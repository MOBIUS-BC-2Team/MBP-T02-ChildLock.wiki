## UC-5 emergencyGuidanceIfPowerLoss
차량의 메인 배터리가 방전되거나 전원이 상실된 상황에서도 후석 탑승자가 차량 내부에 고립되지 않도록 비상 개방 절차를 안내하는 것을 목적으로 한다.  

## 입력값
- detectRearDoorHandelPull - 차량 내부 손잡이 조작 감지
- isMainPowerAvailable - 메인 전원 사용 가능 여부
- isBackupPowerAvailable - 예비 전원 사용 가능 여부

## 출력값
- releaseDoorLatch - 도어 래치 잠금 해제

## FlowChart
<img width="720" height="1107" alt="image" src="https://github.com/user-attachments/assets/9cf96046-7053-43f4-b875-ebec364f379b" />
