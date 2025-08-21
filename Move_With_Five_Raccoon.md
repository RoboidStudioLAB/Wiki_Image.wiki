# 예제 설명

1. 여러 대의 라쿤을 대상으로, loop()와 setup() 에서 병렬 동작 및 setup()에서 여러 대의 라쿤 동작을 테스트 하기 위해 작성되었습니다.
2. 라쿤 5대가 임의로 설정된 움직임을 수행하는 예제입니다.
3. 2025 여름 전시회에서 사용된 예제입니다.

# 준비물 및 방법
1. 라쿤 5대를 준비합니다.
2. 라쿤을 `라쿤 0 - 라쿤 1 - 라쿤 2 - 라쿤 3 - 라쿤 4` 순서로 배치합니다.
3. 순서가 바뀌었을 경우, 재배치해 주세요.

# 코드 설명

## 전체 개요
- 라쿤 5대가 동시에 다양한 동작을 수행합니다.
- 각 함수는 라쿤의 초기화, 동작, 상태 복귀 등을 담당합니다.

## 주요 함수 설명

- ** setup() **
  시작하기
<img width="279" height="518" alt="image" src="https://github.com/user-attachments/assets/991113af-60f5-4094-a079-ffde1b1a3750" />

<br>
- **init_set()**  
  라쿤 0~4를 각도 제어모드로 설정하고, 관절 각도 제어 속도를 지정합니다.
<img width="416" height="387" alt="image" src="https://github.com/user-attachments/assets/d5cbea1e-f94d-46c6-b65e-14c883c05c55" />
<br>

- **Init_list()**  
  배열(array)에 설정값을 반영합니다.
<img width="320" height="171" alt="image" src="https://github.com/user-attachments/assets/56c575f3-81f8-441b-8ebd-7ca075cdc432" />
<br>

- **Init_loop_var()**  
  무한 반복 동작 시 플래그를 설정합니다.
<img width="310" height="136" alt="image" src="https://github.com/user-attachments/assets/0759f1da-d4a4-435b-9d88-d9b7710e39b6" />
<br>

- **Small_Wave1()**  
  라쿤 0~4가 동시에 동작하는 함수입니다.
<img width="1038" height="271" alt="image" src="https://github.com/user-attachments/assets/762a95c1-db8e-4c57-84e5-e407815256f0" />
<br>

- **Small_Wave2()**
  라쿤 0~4가 동시에 동작하는 함수입니다.
<img width="1007" height="273" alt="image" src="https://github.com/user-attachments/assets/2bc901a3-30ca-4035-94e0-95742d795d24" />
<br>

- **Wave_A()**  
  - Init_Wave_A(): 첫 번째 동작  
<img width="947" height="358" alt="image" src="https://github.com/user-attachments/assets/a8277cf8-3dde-409d-ab8b-b548295d8151" />
<br>

  - Increase_A(): 두 번째 동작  
<img width="1045" height="677" alt="image" src="https://github.com/user-attachments/assets/ac3fe822-acc4-4b0a-9f09-48fdacfce75c" />
<br>

  - Decrease_A(): 세 번째 동작
<img width="1094" height="554" alt="image" src="https://github.com/user-attachments/assets/3cb1302e-4dbc-46f6-8966-1dd3c9c76cb0" />
<br>

- **five()**  
  ACT_2()에서 라쿤 0~4의 배열을 설정합니다.
<img width="454" height="229" alt="image" src="https://github.com/user-attachments/assets/33b45a40-d352-43e3-8738-80004118fe65" />
<br>

- **release()**  
  라쿤 0~4 그리퍼를 해제합니다.
<img width="266" height="171" alt="image" src="https://github.com/user-attachments/assets/0c9c6139-3881-49bb-a1fd-9470c6fb7b5c" />
<br>

- **Home()**  
  라쿤 0~4의 엔코더를 상태로 복귀시킵니다.
<img width="494" height="203" alt="image" src="https://github.com/user-attachments/assets/208bc84f-8133-4a2f-9ffe-b22c1d0c6be3" />
<br>

- **Zero()**
  라쿤 0~4의 엔코를 zero 상태로 설정합니다.
<img width="470" height="199" alt="image" src="https://github.com/user-attachments/assets/e188bc94-83c4-4d12-85fa-e4e101b6202a" />
<br>

- **ACT_1()**  
  라쿤 0~4를 각각 동작시키는 함수입니다.
<img width="1035" height="819" alt="image" src="https://github.com/user-attachments/assets/4c3efcce-6938-4c46-a365-18a239715f99" />
<br>

- **ACT_2()**  
  라쿤 0~4를 각각 동작시키는 함수입니다.
<img width="490" height="847" alt="image" src="https://github.com/user-attachments/assets/9718d52d-c463-41ac-9c56-f953e1e32235" />
<br>

- **ACT_3()**  
  라쿤 0~4를 각각 동작시키는 함수입니다.
<img width="508" height="768" alt="image" src="https://github.com/user-attachments/assets/566ddc32-9786-45cc-8f24-aa7659147cd3" />
<br>

- **ACT_4()**  
  라쿤 0~4를 각각 동작시키는 함수입니다.
<img width="505" height="1155" alt="image" src="https://github.com/user-attachments/assets/b75449bc-d314-4e4f-8271-43e64f668bba" />
<br>

- **ACT_5()**  
  라쿤 0~4를 각각 동작시키는 함수입니다.
<img width="494" height="668" alt="image" src="https://github.com/user-attachments/assets/a25cd841-c56b-4544-b55b-f092fe7eeed2" />
<br>

- **Finsh()**  
  마지막 동작을 수행하고, 20초 대기 후 종료합니다.
<img width="996" height="695" alt="image" src="https://github.com/user-attachments/assets/b71ebf2d-c63f-45c8-9e8e-dfaf884bae8a" />
<br>
