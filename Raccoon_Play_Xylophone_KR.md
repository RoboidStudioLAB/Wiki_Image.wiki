# [Play_Xylophone]

**해당 문서는 Raccoon의 테스트 예제 설명 문서입니다.**


***

#### [하드웨어 설명](https://github.com/RoboidStudioLAB/Wiki_Image/wiki/%EB%9D%BC%EC%BF%A4-%ED%95%98%EB%93%9C%EC%9B%A8%EC%96%B4-%EC%84%A4%EB%AA%85)

#### [블록 컴포저 바로가기](https://rbmate.com/BlockComposer/)
  
#### [로보메이션 깃허브 바로가기](https://github.com/RobomationLAB)

#### [초보자를 위한 블록컴포저 환경설정 가이드](https://github.com/RoboidStudioLAB/Wiki_Image/wiki/%EB%B8%94%EB%A1%9D%EC%BB%B4%ED%8F%AC%EC%A0%80-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95-%EA%B0%80%EC%9D%B4%EB%93%9C)

***


Raccoon이 악보에 맞춰 실로폰을 연주하는 예제입니다.
<br>
예제는 **악보**, **시작 위치 이동**, **건반 타격**, **음 각도 이동** 기능으로 동작합니다.
<br>

  ![영상](https://github.com/user-attachments/assets/c98b01d1-8045-4e58-b69f-3795bcd49049)
 
<br><br>


---


## 1. 준비물

[*예제 파일 다운로드*](https://www.dropbox.com/scl/fi/qfy0d8zu9ey9oe13lejax/Raccoon_Keyboard_Typing.py?rlkey=qgfx0zc0tefwx7ai0kjuxfb8n&st=q20p6q1b&dl=0)

| 제품명(수량) | 이미지 | 제품명(수량) | 이미지 |
| :---: | :---: | :---: | :---: |
| Raccoon<br> (1개) | <img width="200" alt="Image" src="https://github.com/user-attachments/assets/6aed75da-3092-4295-9ef7-e8956efa5bae" /> | 실로폰용 말단 장치<br> (1개) | <img width="200" alt="Image" src="https://github.com/user-attachments/assets/f94e3aae-e7ef-447d-921e-71b026d86c87" /> |
| 실로폰<br> (1개) | <img width="200" alt="Image" src="https://github.com/user-attachments/assets/dba46449-236b-4273-bb72-1256359cb4c0" /> | Block Composer | <img width="200" alt="Image" src="https://github.com/user-attachments/assets/f06909aa-91f6-4f47-8c4d-2a0044d99c49" /> |

<br><br>


---


## 2. 초기 환경 구성
- Raccoon의 **대시보드**를 켜 **각도 제어 모드**로 변경합니다.

  <img width="1000" alt="Image" src="https://github.com/user-attachments/assets/df8ecab3-8739-4bff-9cb5-9d45cdd1442d" />

<br>

  <img width="1000" alt="Image" src="https://github.com/user-attachments/assets/8b0bb1a2-43db-44fe-95b2-7d1e80c83565" />


<br><br>

- RaccoonBot의 각도를 위에서부터 **21, -65, -52, 0**으로 설정하여 **실로폰 연주 준비 자세**로 이동합니다.

  <img width="1000" alt="Image" src="https://github.com/user-attachments/assets/91f98b82-1757-4f7c-b0d1-4b24a3577e6a" />

<br>

  <img width="500" alt="Image" src="https://github.com/user-attachments/assets/628d7508-d10e-4e88-a380-71196ccd79e4" />


<br><br>

- RaccoonBot의 **실로폰 연주 준비 자세**에 맞춰 **말단 장치 끝** 부분이 실로폰의 **가운데 건반 바깥쪽**에 오도록 배치합니다.
  
  <img width="500" alt="Image" src="https://github.com/user-attachments/assets/f03301e8-6af5-42c8-a1f1-5427d3efa00b" />


<br><br>

- 이후 RaccoonBot의 **말단 장치 끝** 부분을 건반마다 위치시키고 **Joint 1번의 각도**를 확인하고 기록합니다.

  ![image](https://github.com/user-attachments/assets/7c0af05e-3e12-4c50-9b51-6e42bec4b83a)

<br>

  <img width="1000" alt="Image" src="https://github.com/user-attachments/assets/16d1d24a-2812-4023-bd61-98b164ef8a3c" />


<br><br>

- 기록한 **Joint 1번의 각도**를 음에 맞춰 **각도값**을 수정합니다.

  <img width="400" alt="Image" src="https://github.com/user-attachments/assets/50ffca25-58e8-4798-9315-8fd4f1973e63" />


<br><br>

### 악보 작성 방법

- **시작하기():** 의 아래 **if문** 하나를 복사하여 아래 붙여넣습니다.

  <img width="400" alt="Image" src="https://github.com/user-attachments/assets/d9966f64-3c63-4340-bbac-873243735cf7" />


<br><br>

- **song = "노래제목"** 을 수정하고 아래 축소된 블록을 **확장**하여 악보를 작성합니다.

  <img width="400" alt="Image" src="https://github.com/user-attachments/assets/7f5683d2-3afd-40a4-9aa1-29092f3e7801" /> <img width="400" alt="Image" src="https://github.com/user-attachments/assets/2f8c9861-eac3-4434-82b7-9a8248786fdd" />


<br><br>

- 기능은 다음과 같습니다.
  | 표시 | 기능 |
  | --- | --- |
  | 도(C4) | **Joint 1**을 **도**에 해당하는 각도로 이동합니다. |
  | 레(D4) | **Joint 1**을 **레**에 해당하는 각도로 이동합니다. |
  | 미(E4) | **Joint 1**을 **미**에 해당하는 각도로 이동합니다. |
  | 파(F4) | **Joint 1**을 **파**에 해당하는 각도로 이동합니다. |
  | 솔(G4) | **Joint 1**을 **솔**에 해당하는 각도로 이동합니다. |
  | 라(A4) | **Joint 1**을 **라**에 해당하는 각도로 이동합니다. |
  | 시(B4) | **Joint 1**을 **시**에 해당하는 각도로 이동합니다. |
  | 또(C5) | **Joint 1**을 **또**에 해당하는 각도로 이동합니다. |
  | (띄어쓰) | **Joint 1**을 **반박자** 쉽니다. |


<br><br>


---


## 3. 작동하기
- 오른쪽 위 **실행 버튼**을 클릭합니다.

  <img width="1000" alt="Image" src="https://github.com/user-attachments/assets/e29aa02b-faec-418b-9f47-a35e5e69cdf1" />


<br><br>

- 사용자가 코드를 실행해 **미리 작성된 악보** 또는 **새롭게 작성한 악보**를 선택합니다.

  <img width="1000" alt="Image" src="https://github.com/user-attachments/assets/27057df5-add4-470b-b4bb-6389b5673905" />


<br><br>

- RaccoonBot이 악보에 맞춰 이동하여 **건반을 타격**하며 실로폰을 연주합니다.

  <img width="715" height="166" alt="Image" src="https://github.com/user-attachments/assets/237277ba-68a3-42e8-8a9b-6d395765a971" />


<br><br>


---


## 4. 오류 발생시 해결 방법
- 발생 가능한 오류에 대해서 적어두는 란 입니다.

<br><br>


---


## 5. 작동 알고리즘
- 사용자가 코드에 반복 타이핑할 문장을 **영어**로 **["문장"]** 입력하고 코드를 실행합니다. 

  <img width="500" alt="Image" src="https://github.com/user-attachments/assets/78056e0e-83d0-4392-a9c0-40b78b0fce89" />

<br><br>

- Raccoon이 **타이핑 자세**로 이동 후 **로그 출력**과 **BEEP 소리**와 함께 타이핑을 시작합니다.

  <img width="500" alt="Image" src="https://github.com/user-attachments/assets/34250add-1295-4f03-a9b1-9cd1ad9e8a80" />

<br><br>

- 대문자는 **Caps Lock 토글**로 제어하여 입력합니다.

  <img width="500" height="150" alt="Image" src="https://github.com/user-attachments/assets/73b41e4c-7390-4573-9e8a-c1aa441eb596" />

<br><br>

- 입력 도중 실시간으로 잘못된 키 입력을 감지하며 **오입력**시 **ENGINE 소리**와 함께 **단어를 건너뛰고 Enter** 후 다음 단어로 진행합니다.

  <img width="500" alt="Image" src="https://github.com/user-attachments/assets/589bf472-e314-411e-bfb2-37913c58b777" />

<br><br>

- 오류 없이 문장 입력을 완료하면 초기 자세로 돌아와 **GOOD JOB 소리**를 내고 다음 문장을 다시 작성합니다.

<br><br>

---


## 6. 코드 설명
<details>
<summary><b>라이브러리</b></summary>
    
``` python
from roboid import *        # RaccoonBot 제어를 위한 라이브러리
import threading            # 멀티스레딩(동시에 여러 작업 실행) 지원
import keyboard             # 키보드 입력 감지 라이브러리 (Windows 관리자 권한 필요)
import ctypes               # Windows API 호출 (Caps Lock 상태 확인용)
import time                 # 시간 관련 함수 (대기, 경과시간 계산 등)
from threading import Lock  # 스레드 동기화를 위한 Lock 객체
```
</details>

---

<details>
<summary><b>초기 상태 정의</b></summary>
    
``` python
robot = Raccoon()             # 로봇 객체 생성 → RaccoonBot 제어 시작
start_time = time.time()      # 프로그램 시작 시간 기록 (로그 경과시간 표시용)
input_detection_lock = Lock() # 입력 감시 스레드와 메인 루프 동기화용 Lock
```
</details>

---

<details>
<summary><b>로그 출력</b></summary>
    
``` python
def log(msg, level="info"):
    elapsed = time.time() - start_time   # 시작 시각 이후 경과시간
    color_codes = {                      # 로그 색상 정의
        "start": 37, "ready": 92, "warn": 33,
        "error": 31, "key": 32, "default": 37
    }
    color = color_codes.get(level, 37)   # 레벨별 색상 선택
    # [시간] 메시지 (색상) 형태로 출력
    print(f"\033[90m[{elapsed:8.2f}s]\033[0m \033[{color}m{msg}\033[0m")
```
</details>

---

<details>
<summary><b>상태 변수</b></summary>
    
``` python
unexpected_input_detected = False   # 잘못된 키 입력이 감지되었는지 여부
current_expected_key = None         # 현재 입력을 기다리는 키
last_detection_time = 0             # 마지막 잘못된 입력 감지 시간
cooldown_secs = 1.5                 # 잘못된 입력 후 일정 시간 무시(중복 방지)
```
</details>

---

<details>
<summary><b>함수</b></summary>

<br>

<details>
<summary><b>Caps lock 상태 반환</b></summary>
    
``` python
def is_capslock_on():
    # Windows API(User32.dll)에서 Caps Lock 상태(0x14 키 코드) 읽기
    return ctypes.WinDLL("User32.dll").GetKeyState(0x14) & 0x0001 != 0
```
</details>

<br>
    
<details>
<summary><b>잘못된 키 입력 감지</b></summary>
    
``` python
def monitor_unexpected_keys(expected_key_getter):
    """
    예상한 키가 아닌 다른 키가 눌리면 감지해서
    - 로봇이 경고음을 내고
    - 해당 단어 입력을 중단
    """
    global unexpected_input_detected, last_detection_time
    while True:
        with input_detection_lock:   # 스레드 동기화
            now = time.time()
            expected_key = expected_key_getter()  # 현재 기대 키

            # 입력 감시 중지 조건
            if (expected_key is None or unexpected_input_detected or
                (now - last_detection_time < cooldown_secs)):
                time.sleep(0.1)
                continue

            # 현재 눌린 키 목록
            pressed_keys = keyboard._pressed_events.copy()
            expected_codes = keyboard.key_to_scan_codes(expected_key) if expected_key else []

            # 예상 외 키가 눌렸는지 확인
            for code in pressed_keys:
                if code not in expected_codes:
                    if not keyboard.is_pressed(expected_key):  # 기대 키도 아닌 경우
                        robot.sound("ENGINE")                 # 경고음
                        unexpected_input_detected = True
                        last_detection_time = time.time()
                        keyboard._pressed_events.clear()      # 키 상태 초기화
                        log("Unexpected key detected! Skipping to next word.", "error")
                        break
        time.sleep(0.05)  # CPU 과부하 방지
```
</details>

<br>

<details>
<summary><b>입력 대기 중인 키</b></summary>
    
``` python
def get_expected_key():
    return current_expected_key
```
</details>
    
<br>
    
<details>
<summary><b>타이핑 및 재시도</b></summary>
    
``` python
def try_key_press(move_func, x, y, z, key_name, max_attempts=2, **kwargs):
    """
    로봇이 키를 눌렀다고 판단될 때까지 최대 max_attempts번 재시도
    """
    for attempt in range(max_attempts):
        if unexpected_input_detected:  # 오입력 발생 시 즉시 종료
            log(f"Aborted key press [{key_name}] due to unexpected input", "default")
            return "unexpected"

        result = move_func(x, y, z, key_name, **kwargs)  # 실제 키 누르기 실행
        if result == True:
            return True
        elif result == "unexpected":
            return "unexpected"
        log(f"Retrying [{key_name}] (Attempt {attempt + 2})")
    log(f"Failed to press [{key_name}] after {max_attempts} attempts.", "error")
    return False
```
</details>
    
<br>
    
<details>
<summary><b>실제 키다운 감지</b></summary>
    
``` python
def move_key(x, y, z, key, z_after=10, timeout=3, log_key_name=None):
    """
    로봇이 지정된 좌표(x, y, z)로 이동 → 키 누름 → 입력 감지
    성공 시 True, 실패 시 False, 오입력 발생 시 "unexpected" 반환
    """
    global current_expected_key
    if unexpected_input_detected:
        log(f"Aborting [{log_key_name or key}] before movement due to unexpected input")
        return "unexpected"

    current_expected_key = key
    robot.move_to(x, y, z_after)   # 안전 높이로 이동
    robot.move_to_async(x, y, z)   # 키 누르기 (비동기)

    start_wait = time.time()
    while time.time() - start_wait < timeout:
        if unexpected_input_detected:   # 중간에 오입력 발생 시 중단
            robot.move_to(x, y, z_after)
            current_expected_key = None
            return "unexpected"
        
        if keyboard.is_pressed(key):    # 올바른 키 입력 확인
            log(f"Key press detected: [{key.upper()}]", "key")
            keyboard._pressed_events.clear()  # 입력 상태 초기화
            time.sleep(0.05)
            robot.move_to(x, y, z_after)     # 키에서 손 떼기
            time.sleep(0.01)
            current_expected_key = None
            return True
        time.sleep(0.01)

    # 제한 시간 초과
    log(f"Timeout waiting for key press: [{key}]", "error")
    robot.move_to(x, y, z_after)
    current_expected_key = None
    return False
```
</details>
    
<br>
    
<details>
<summary><b>키 매핑</b></summary>
    
``` python
def key_mapping(letter):
    """
    각 키 문자에 해당하는 (x, y, z) 좌표 반환
    설치된 키보드 위치에 따라 보정 필요
    """
    coords = {
        # 생략
    }
    return coords.get(letter)
```
</details>
    
<br>
    
<details>
<summary><b>Caps lock 토글</b></summary>
    
``` python
def toggle_capslock(should_be_on):
    # 현재 Caps Lock 상태와 원하는 상태가 다를 때만 동작
    if is_capslock_on() != should_be_on:
        # 'caps lock' 키에 해당하는 로봇 좌표 가져오기
        x, y, z = key_mapping('caps lock')

        # 로그 출력: CAPS ON 또는 CAPS OFF
        log(f"{'CAPS ON' if should_be_on else 'CAPS OFF'}", "warn")

        # 로봇팔을 해당 좌표로 이동시켜 Caps Lock 키를 눌러 상태 변경
        return try_key_press(move_key, x, y, z, 'caps lock',
                             z_after=10, log_key_name='Caps lock')
    # 이미 원하는 상태라면 아무 동작 없이 True 반환
    return True

```
</details>
</details>

---

<details>
<summary><b>초기 설정</b></summary>
    
``` python
words = ["Hello World"]  # 여러 문장은 ["문장1", "문장2"] 형태로 작성
word_idx = 0             # 현재 문장 인덱스
i = 0                    # 현재 글자 인덱스

robot.lock_vert()                       # 수직축 고정
robot.move_to(0, 15, 15)                # 초기 위치로 이동
log("System starting...", "start")
log("Loading key mappings...", "start")
log(f"Initial Caps Lock state: {'ON' if is_capslock_on() else 'OFF'}", "start")
log(f"Sentence settings: \"{words[0]}\"", "start")
log("System ready", "ready")
robot.sound("BEEP")                     # 준비 완료 신호음
```
</details>

---

<details>
<summary><b>잘못된 입력 감지 시작</b></summary>
    
``` python
threading.Thread(target=monitor_unexpected_keys, args=(get_expected_key,), daemon=True).start()
```
</details>

---

<details>
<summary><b>메인 루프</b></summary>
    
``` python
while True:
    # 1) 오입력 발생 시 처리
    if unexpected_input_detected:
        with input_detection_lock:
            x, y, z = key_mapping('enter')
            unexpected_input_detected = False
            try_key_press(move_key, x, y, z, 'enter', z_after=10, log_key_name='Enter')
            i = 0
            word_idx = (word_idx + 1) % len(words)  # 다음 문장으로 전환
            robot.move_to(0, 15, 15)
            log(f'Ready to typing: "{words[word_idx]}"', "ready")
            wait(500)
            robot.sound("BEEP")
        continue

    cur_word = words[word_idx]

    # 2) 문장 끝나면 엔터 + 다음 문장
    if i >= len(cur_word):
        log(f"Finished typing: \"{cur_word}\"", "ready")
        x, y, z = key_mapping('enter')
        try_key_press(move_key, x, y, z, 'enter', z_after=10, log_key_name='Enter')
        i = 0
        word_idx = (word_idx + 1) % len(words)
        robot.move_to(0, 15, 15)
        robot.sound_until_done("GOOD JOB", 1)
        wait(100)
        log(f'Ready to typing: "{words[word_idx]}"', "ready")
        wait(500)
        robot.sound("BEEP")
        continue

    letter = cur_word[i]

    # 3) 공백 입력 처리
    if letter == ' ':
        x, y, z = key_mapping('space')
        log(f"Move to [Space] at {(x, y, z)}")
        try_key_press(move_key, x, y, z, 'space', z_after=10, log_key_name='Space')
        i += 1
        continue

    # 4) 알파벳 처리 (대소문자 구분)
    elif letter.isalpha():
        lower_letter = letter.lower()
        if letter.isupper():
            if toggle_capslock(True) == "unexpected":
                continue
        x, y, z = key_mapping(lower_letter)
        log(f"Move to type [{letter}] at {(x, y, z)}")
        if try_key_press(move_key, x, y, z, lower_letter, z_after=10) == "unexpected":
            continue
        if letter.isupper():
            if toggle_capslock(False) == "unexpected":
                continue

    # 5) 특수문자 처리
    else:
        coords = key_mapping(letter)
        if coords:
            x, y, z = coords
            log(f"Move to type [{letter}] at {coords}")
            try_key_press(move_key, x, y, z, letter, z_after=10)

    i += 1
```
</details>

<br><br>


---


## 7. 관련 내용

[4DoF Kinematics](https://github.com/RoboidStudioLAB/Wiki_Image/wiki/4Dof-Kinematics(%EA%B8%B0%EA%B5%AC%ED%95%99))

<br>

<img width="10000000" alt="Image" src="https://github.com/user-attachments/assets/aa6d40b2-2d90-4a5e-90b4-1e3049b714db" />

<br><br>
