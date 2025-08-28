
# P 제어

## 피드백 제어
P 제어를 이해하기 위해서는 먼저 피드백 제어의 개념을 알아야 합니다.
<br>
피드백 제어는 말 그대로 출력 결과를 다시 입력으로 되돌려 제어하는 방식으로, 흔히 **폐루프 제어**라고도 합니다.


<img width="800" alt="image" src="https://github.com/user-attachments/assets/0a239298-3f74-4bec-9adf-188fed406398" />

<br><br><br>

---
## PID 제어 (비례, 적분, 미분 제어)란?

자동제어는 감지기 및 센서로 부터의 신호를 읽고, 목표치와 비교하면서  
설비기기의 운전 및 정지 등 "조작량"을 제어하고 목표값에 가깝게 하는 명령입니다.  
  
여기서 "조작량" 을 목표값과 현재 위치의 차이에 비례한 크기로 생각하고  
조금씩 조절하는 방법이 "비례 제어" 라고 합니다.  
  
비례제어의 일반적인 제어방식으로는 "PID"가 있습니다.

**P 동작 : Proportional 동작 (비례 동작)**

**I 동작 : Integral 동작 (적분 동작)**

**D 동작 : Differential 동작 (미분 동작)**


***P 제어***

<img width="488" height="267" alt="image" src="https://github.com/user-attachments/assets/66ff2674-9858-44e6-bb90-e3d38a42c8bc" />

  
<br><br>

***PI 제어***

<img width="429" height="253" alt="image" src="https://github.com/user-attachments/assets/f5109354-68c8-4f20-bdb1-5a6b14cfb961" />

  
<br><br>

***PID 제어***

<img width="496" height="255" alt="image" src="https://github.com/user-attachments/assets/76af8b80-b3c6-4b62-b039-3179a6924b30" />





---

## P 제어란

***P제어(비례제어)는 목표값과 현재 값의 차이에 비례하여 조작량을 조절하는 제어방식입니다.***

### P 제어 기본 개념

**수식 : u(t)= Kp x ​e(t)**

**u(t) : 제어기 출력 ,  e(t) : 오차 ,  Kp : 비례 이득 (Proportional gain)**

> 제어기의 출력 u(t)는 오차 e(t) = r(t) - y(t) (목표값 - 실제값)에 비례하는 제어 방식입니다.

> 오차가 클수록 제어 입력도 커지고, 오차가 작으면 제어 입력도 작아집니다.

<br>

### P 제어의 특징


***빠른 반응***

> 오차에 즉각적으로 반응하여 시스템을 빠르게 목표값 근처로 끌어갑니다.  

> Kp 값이 클수록 응답 속도가 빨라집니다.

***잔류 오차***

> P 제어만 사용할 경우, 목표값에 완전히 일치하지 않고 일정한 오차가 남을 수 있습니다.

> 이는 시스템의 외란이나 부하를 이겨내기 위해 어느 정도 오차가 필요하기 때문입니다.

***안정성과 진동***

> Kp가 너무 작으면 반응이 느려지고, 

> Kp가 너무 크면 시스템이 과도하게 반응해서 진동하거나 불안정해질 수 있습니다.


<br><br>

***

## P 제어의 응답곡선

<br>

<img width="411"  alt="image" src="https://github.com/user-attachments/assets/d414870c-1756-4785-8d22-df3797635fbd" />

> 위 그래프는 응답곡선으로, 시간에 대한 output의 자취 곡선을 뜻한다.

> 응답시간은 현재 output이 목표 output에 도달하는 시간으로, 가장 이상적인 것은 응답시간과 오차가 0에 가까운 것이다.


<br><br>

***

## P 제어의 한계

***하지만, P 제어는 현재 출력값이 목표 출력값에 도달하지 못하고 진동하는 오실레이션 현상이 발생한다는 단점이 있다.***

<br>

<img width="541"  alt="image" src="https://github.com/user-attachments/assets/7fb34509-5dae-48b3-9330-c76288c034ba" />

<br><br>

> P gain 값이 클 때 :  응답 시간은 0에 가까워지지만, 진동은 커져서 오차는 크게 발생

> P gain 값이 작을 때 : 진동은 작아지지만(오차는 작아지지만), 응답 시간이 길어짐


<br><br>

*** 



## 출처
https://thisisreal.tistory.com/8

