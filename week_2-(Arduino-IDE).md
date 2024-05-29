# 2주차 아두이노 IDE 설치 및 ESP32 내부 LED 구현
## 1. 아두이노 IDE 설치
### 1-1. 프로그램 다운로드
* [아두이노 IDE](https://www.arduino.cc/en/software)에서 각자 OS에 맞게 다운로드

![IDE1](https://github.com/JINEEH/JINEEH/assets/100738657/633cc8df-40c9-408d-af19-ade43995f209)
* Just Download만 클릭하여 다운
![IDE2](https://github.com/JINEEH/JINEEH/assets/100738657/af4fa436-606a-4ec9-9ddb-53b53e1030bd)
### 1-2. 보드매니저 설정
* 추가 보드 관리자에 <https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json> 삽입 후 저장
![IDE3](https://github.com/JINEEH/JINEEH/assets/100738657/beb32654-ef26-417b-9d3c-fd436f89c9dd)
* esp32 검색 후 설치
![IDE4](https://github.com/JINEEH/JINEEH/assets/100738657/4d7696e2-08a7-4b40-8e97-057ec757d9c1)
1-3. 보드 및 포트 설정
* <ESP32 Dev Module> 선택 및 ESP32와 연결된 usb 포트 설정
![IDE5](https://github.com/JINEEH/JINEEH/assets/100738657/64040aaa-8963-45cb-adfe-7732240ac66f)
![IDE6](https://github.com/JINEEH/JINEEH/assets/100738657/6c5da72e-8b35-4ddf-9420-c692e5f7d8c9)
1-4. 드라이버 설치(CP210x 드라이버 미설치 오류일시 해당됨)
* 윈도우 우클릭 후 장치관리자에서 포트 확인
* <https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads> 드라이브 설치 후 업데이트
## 2. ESP32
### 2-1. 정의: 저전력, 고성능의 마이크로컨트롤러
### 2-2. 특징: 듀얼코어 32비트, 초저전력, 무선연결 지원(와이파이, 블루투스), 주변 장치 인터페이스, 아두이노와 호환, SoC(System on a Chip)
## 3. 아두이노
### 3-1. 정의: 오픈 소스를 지향하는 마이크로컨트롤러를 내장한 기기 제어용 기판(IDE)
## 4. ESP32 내부 LED 구현
* 코드 업로드 화면 영상
https://github.com/JINEEH/JINEEH/assets/100738657/efb0c552-0911-4f93-94eb-2b640f2d16ea
* ESP32 내부 LED 실행 결과 영상
https://github.com/JINEEH/JINEEH/assets/100738657/e4b407f1-ee4a-426f-a965-e281095816c5
### 4-1. ESP32 내부 LED 구현시 참고 영상
* [참고 영상1](https://youtu.be/SwsSZYibNeM?si=Vrs1PnN2zB3qA5aS)
* [참고 영상2](https://youtu.be/tkDJQkB9eEY?si=eSjt7Z10oCRkaIYh)
