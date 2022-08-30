# Total Architecture  

![total architecture](https://user-images.githubusercontent.com/74483608/187327943-62decf7b-43ef-4209-8aa5-af9efcbf96f0.png)


## Web
- Youtube live를 홈페이지에 embed
- S3에 이미지, 음성 메시지 저장
- EC2에서 서버 구동
    - DB: MySQL
    - BE: Django
    - Google OAuth login
- RE: react
## Robot
- RaspberryPi(RPI)
    - OpenCV 영상 인식
    - Picovoice hot word 감지
    - Google STT에 command voice 보내 text 받아오기
    - 온습도 센서, 초음파센서, 터치 센서, 가스 센서 값 DB 업로드
    - OLED 이용 표정 표시
    - 마이크 이용 음성 인식
    - ESP32와 시리얼 통신
- ESP32
    - 서보 모터 Control
    - Gyro sensor 이용 균형 잡기
    - 부저 

## Tools
- Gitlab
- Jira
- Notion

last modified on 18 Aug, 2022