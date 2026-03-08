# controlRearPassengerDoor
## 함수 설명
후석 탑승자가 내부 손잡이를 당겨 도어 개방을 시도하면, 시스템은 차일드 락 및 차량 상태를 확인하여 개방을 허용하거나 차단한다.   
   

## 입력값
isHandlePulled : 내부 도어 손잡이 입력   
isSafetyValid : 차량 안전 조건 충족 여부   
isLatchSensorError : 도어 래치 센서 이상 여부   
isECUError : ECU 오류 여부   
isPowerError : 차량 전원 불안정 여부   
isChildLockActive : 전자식 차일드락 시스템 상태   
   
   
## 출력값
doorOpenStatus : 도어 개방 상태   

## FlowChart
<img width="517" height="1393" alt="UC02_FlowChart" src="https://github.com/user-attachments/assets/b1a9952e-dbb3-4621-89c6-cd9875a8a047" />


