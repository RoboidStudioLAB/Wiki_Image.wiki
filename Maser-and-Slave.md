# 라쿤 Master and Slave 예제

<br> 

**해당 예제는 라쿤 개발 프로젝트 중, 인턴이 작성한 테스트 예제입니다.**

**블록 컴포저 바로가기** 
[Block Composer](https://rbmate.com/BlockComposer/)
  
**로보메이션 깃허브 바로가기**
[Robomation github](https://github.com/RobomationLAB)
***

### [초보자를 위한 블록컴포저 환경설정 가이드](https://github.com/RoboidStudioLAB/Wiki_Image/wiki/%EB%B8%94%EB%A1%9D%EC%BB%B4%ED%8F%AC%EC%A0%80-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95-%EA%B0%80%EC%9D%B4%EB%93%9C)
### [ 하드웨어 설명 ](https://github.com/RoboidStudioLAB/Wiki_Image/wiki/%EB%9D%BC%EC%BF%A4-%ED%95%98%EB%93%9C%EC%9B%A8%EC%96%B4-%EC%84%A4%EB%AA%85)

***

<br>
# 예제 설명

1. 라쿤0 : Master , 라쿤1 : Slave 
2. Master를 손으로 움직이면, 이에 맞게 Slave가 동작합니다.
3. home 버튼 클릭 시, Master와 Slave 모두 home 상태로 돌아옵니다.
4. play 버튼 클릭 시, 말단 장치 고정 수직/ 수평으로 설정됩니다.
5. erase 버튼 클릭 시, 말단 장치 고정 안함으로 설정됩니다.
6. pick 버튼 클릭 시, 말단 장치로 잡기 / 놓기가 동작합니다.
7. 2025 여름 전시회에서 사용된 예제입니다.

***

# 준비물 및 주의사항
1. 라쿤 2대를 준비합니다. (라쿤0 : Master , 라쿤1 : Slave)
2. Block Composer에서 소스코드를 불러온 뒤, 로봇과 연결해줍니다.
3. Slave가 Master의 움직임을 따라가지 못한다면, Master를 움직여서 Slave의 엔코더값에 맞춰주세요.
***

# 코드 설명

## 코드 개요
1. 라쿤0 을 움직이면, 이에 맞게 라쿤1이 동작합니다.
2. P 제어 개념을 사용하여, 작성되었습니다.
3. 라쿤의 속도 제어 모드를 사용하였습니다.
***

## Flow Chart

<details>
<summary>Flow Chart 확인</summary>
<img width="875" height="591" alt="image" src="https://github.com/user-attachments/assets/fd5596be-861c-469b-b8e3-5fe22c8c836f" />

</details>

***

## 주요 함수 설명

<details>
<summary> 시작하기 </summary>
<img width="397" height="317" alt="image" src="https://github.com/user-attachments/assets/42bacc32-f718-4ca5-886e-58ab3636eb01" />
</details>

<details>
<summary>기본 설정 함수</summary>

<img width="356" height="173" alt="image" src="https://github.com/user-attachments/assets/0fd2a442-a7e3-4e80-b7a3-9300ed7573f6" />


</details>

<details>
<summary>Button Event 함수</summary>
<br>
power 버튼 클릭 시,  home상태로 초기화
<br>
<img width="617" height="307" alt="image" src="https://github.com/user-attachments/assets/74d12dbe-5092-4c80-b377-558a827acc3e" />

<br>

play 버튼 클릭 시, 말단 장치 고정을 수직 / 수평으로 설정
<br>
<img width="627" height="801" alt="image" src="https://github.com/user-attachments/assets/41867054-0fdc-4e7b-be7a-61a6436b3de3" />
<br>

erase 버튼 클릭 시, 말단 장치 고정을 안함으로 설정
<br>
<img width="632" height="544" alt="image" src="https://github.com/user-attachments/assets/93cbd7e1-b70e-4c3e-8513-d39bec28bc33" />
<br>

pick 버튼 클릭 시, 말단 장치로 잡기 / 놓기 수행
<br>
<img width="642" height="626" alt="image" src="https://github.com/user-attachments/assets/6c41bf27-2c80-415b-8d15-fe2897983230" />
<br>

</details>

<details>
<summary>제어기 함수</summary>

P제어 개념을 사용하여, 동작시키는 함수
<br>
<img width="864" height="1009" alt="image" src="https://github.com/user-attachments/assets/93c2cc48-6389-4bde-9e74-c2bd49a0a178" />

</details>

<details>
<summary> 주석 </summary>

<img width="532" height="806" alt="image" src="https://github.com/user-attachments/assets/87979595-51a0-46f9-95df-befcdef7102f" />
</details>

***