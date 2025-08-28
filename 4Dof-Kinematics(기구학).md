# [4DoF Kinematics]
 

### 기구학이란?

- 로봇의 **관절 좌표**와 **공간 배치** 간의 **관계**를 다루는 학문입니다.

<br>
 
이 페이지는 로봇팔의 **각 관절 각도**를 이용해 **말단(End-effector)** 위치를 계산하는 방식인 **Forward Kinematics (순기구학)**,
<br>
로봇팔의 **말단(End-effector)** 위치를 이용해 **각 관절의 각도**를 구하는 방식인 **Inverse Kinematics (역기구학)** 에 대해 기술되어 있습니다.

<br>

본 기술 문서에서는 **말단 장치**를 **수평으로 고정**을 기준으로 **3자유도(3DoF, Degrees of Freedom)** 모델을 우선적으로 분석하였고,
<br>
이후 **말단 장치**의 **링크 길이**를 고려하는 방식으로 해석을 진행하였습니다.

<br><br>

---

### 들어가기에 앞서~

- 기구학에서 사용되는 파라미터에 대한 **Raccoon** 로봇팔의 수치는 다음과 같습니다.

| Raccoon | 기구학 |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/6e59013f-3f2f-4256-bdb9-7f7dc80a1d0e" width="600" alt="7_3-1" /> | <img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" height="300" alt="7_3-2" /> |


* **링크 길이** *(단위: mm)* :
  * $L_1 = 0$  *(xy평면 즉, 원점을 Joint 2로 설정하기 위해 0으로 설정)*
  * $L_2 = 100$
  * $L_3 = 100$
  * $L_4 = 92.5$

<br>

* **관절 각도** :
  * $\theta_1 = Joint 1$
  * $\theta_2 = Joint 2$
  * $\theta_3 = Joint 3$
 
 로봇의 말단은 항상 **지면과 수평**으로 설정한다.

<br><br>

 ---
 
 ## 1. Forward Kinematics (순기구학)
 
 각 관절의 각도를 기반으로 **End Effector(말단)** 의 좌표를 구한다.
 
 <div align="center">

  <img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />

 </div>
 
 * **Z 좌표:**
 $$Z = L_1 + L_2 \sin(\theta_2) + L_3 \sin(\theta_2 + \theta_3)$$
 
 * **P (수평 거리):**
 $$P = L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4$$
 
 * **X, Y 좌표:**
 $$X = P \cos(\theta_1), \quad Y = P \sin(\theta_1)$$
 
 * **최종 정리:**

 $$\begin{aligned}
 X &= (L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4)\cos(\theta_1) \\
 Y &= (L_2 \cos(\theta_2) + L_3 \cos(\theta_2+\theta_3) + L_4)\sin(\theta_1) \\
 Z &= L_1 + L_2 \sin(\theta_2) + L_3 \sin(\theta_2+\theta_3) 
 \end{aligned}$$
 

<br><br>

 ---
 
 ## 2.Inverse Kinematics (역기구학)
 
 End Effector의 위치 (X,Y,Z)를 기반으로 각도를 구한다.
 
 ### 1. $\theta_1$ 계산
 <div align="center">
  <img src="https://github.com/user-attachments/assets/17d3bd79-796f-4db8-8b7d-57dabf09db2e" width="500" height="500" alt="7_3-2" />
 </div>
 
 $$\theta_1 = \text{atan2}(Y, X)$$
 
<br><br>

 ### 2. 평면 좌표 변환
 <div align="center">
  <img src="https://github.com/user-attachments/assets/9444fb13-d6f4-4907-894a-c51e8d229e8b" width="500" height="450" alt="7_3-3" />
 </div>
 
 $$H = Z, \quad W = \sqrt{X^2 + Y^2}$$
 $$H' = H - L_4, \quad W' = W$$
 
<br><br>

 ### 3. 거리 D 계산 및 $\theta_3$ 계산 (코사인 법칙)
 <div align="center">
  <img src="https://github.com/user-attachments/assets/5522f899-9c55-426e-b2bc-21c3b8858b9d" width="300" height="250" alt="7_3-4" />
 </div>
 
 $$D = \sqrt{W'^2 + (H' - L_1)^2}$$
 $$\cos(\theta_3) = \frac{L_2^2 + L_3^2 - D^2}{2 L_2 L_3}$$
 $$\sin(\theta_3) = \pm \sqrt{1 - (\cos(\theta_3))^2}$$
 $$\theta_3 = \text{atan2}(\sin(\theta_3), \cos(\theta_3))$$
 
<br><br>

 ### 4. $\theta_2$ 계산
 <div align="center">
  <img src="https://github.com/user-attachments/assets/21f32287-28f6-4697-b248-16e32f756627" width="300" height="250" alt="7_3-5" />
 </div>
 
 $$\beta = \text{atan2}(H'-L_1, W')$$
 $$\cos(\alpha) = \frac{D^2 + L_2^2 - L_3^2}{2 L_2 D}$$
 $$\sin(\alpha) = \pm \sqrt{1 - (\cos(\alpha))^2}$$
 $$\alpha = \text{atan2}(\sin(\alpha), \cos(\alpha))$$
 $$\theta_2 = \beta - \alpha$$
      
<br><br>