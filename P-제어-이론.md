
## P 제어란

***P제어(비례제어)는 목표값과 현재 값의 차이에 비례하여 조작량을 조절하는 제어방식으로 쉽게 이야기하면 오차의 정도가 input에 1차 곡선(y=ax)으로 적용된다는 뜻이다.***

<img width="217" height="76" alt="image" src="https://github.com/user-attachments/assets/dbedd692-eef9-438e-a648-dba41636cc7e" />  

- p 제어는 위 식과 같이 오차를 상수(p gain)와 곱해서 input에 그대로 적용한다.
- 이 p제어에서 사용하는 상수를 p gain이라 하며, 이 상수의 값에 따라 오차에 대한 input 정도가 달라진다. 
- P 제어식 : input = error * p gain**


<br><br>

***

## P 제어의 응답곡선
<img width="411" height="224" alt="image" src="https://github.com/user-attachments/assets/d414870c-1756-4785-8d22-df3797635fbd" />

- 위 그래프는 응답곡선으로, 시간에 대한 output의 자취 곡선을 뜻한다.
- 응답시간은 현재 output이 목표 output에 도달하는 시간으로, 가장 이상적인 것은 응답시간과 오차가 0에 가까운 것이다.


<br><br>

***

## P 제어의 한계

***하지만, p제어는 현재 output이 목표 output에 도달하지 못하고 진동하는 오실레이션 현상이 발생한다는 단점이 있다.***

<img width="541" height="341" alt="image" src="https://github.com/user-attachments/assets/7fb34509-5dae-48b3-9330-c76288c034ba" />

또한 P제어는 비례제어이기때문에 다음과 같은 특징을 가진다.
- p gain 값이 클때 :  응답시간은 0에 가까워지지만, 진동은 커져서 오차는 크게 발생
- p gain 값이 작을때 : 진동은 작아지지만(오차는 작아지지만), 응답시간이 길어짐


<br><br>

*** 



## 출처
https://thisisreal.tistory.com/8

