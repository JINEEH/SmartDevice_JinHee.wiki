# ESP32에서 웹서버 구현
## 1. 학습 목표
    1-1. 센서값을 표시하는 웹서버 구현

## 2. IDC(Internet Data Center)
    2-1. 의미: 인터넷 데이터 센터로 서버를 모아 집중시켜 서버 컴퓨터와 네트워크 회선을 제공하는 시설
    2-2. 특징: 서버 호텔로도 불리며 서버들을 한곳에 모아 안정적으로 운용함
               정전으로 인해 서버가 중단되는 것을 방지하기 위해 여러 발전소에서 전력을 공급받음
               ex) 온라인 게임(MMORPG)에서 주로 사용됨

## 3. DHCP(Dynamic Host Configuration Protocol)
    3-1. 의미: 관리자들이 네트워크에서 IP 주소를 중앙에서 관리/할당하는 활동에 사용되는 프로토콜
    3-2. 특징: 가정 인터넷 접속 네트워크 및 무선랜에서 자동으로 IP주소를 할당받을 수 있음
               DHCP를 사용하지 않는다면 수동으로 IP주소를 할당하고 새로운 주소를 설정해야함
    3-3. 과정: 클라이언트 디바이스가 네트워크에 연결 -> DHCP 요청 메시지 브로드캐스트 -> 요청 수락 적합한 서버 선택 
               -> IP주소 할당을 위해 클라이언트에게 응답 메시지 전송 -> 전송 후 할당된 IP 사용 가능

## 4. SMTP(simple mail transfer protocol)
    4-1. 의미: 인터넷에서 전자 메일을 보낼 때 쓰이는 프로토콜
    4-2. 과정: 연결 설정 단계 - SMTP 클라이언트가 TCP를 이용해 SMTP서버와 세션 설정
               데이터 전송 단계 - SMTP서버에 메일 전송
               연결 해제 단계 - 메일 전송이 완료되면 TCP연결과 SMTP세션 종료

## 5. POP3(Post Office Protocol 3)
    5-1. 의미: 메일 클라이언트가 메일을 자신의 PC로 받을 수 있도록 하는 통신규약
    5-2. 특징: 버전이 POP/POP2/POP3로 총 3가지이지만 보통 POP3를 사용함
               서버에 직접 접속하여 메일을 관리하는 IMAP과 다르게 메일을 자신의 컴퓨터로 가져와 관리 가능

## 6. OSI 7계층
![OSI 7 Layer](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/2d1d0fce-82da-426b-985f-1e1e2b8af00e)

    6-1. 의미: 네트워크 통신에서 발생하는 충돌을 완화하기 위해 ISO에서 제정한 컴퓨터 통신을 표준화하는 모델
    6-2. 계층별 설명
         7. 응용(Application) 계층: 사용자가 네트워크에 접근 가능, 사용자 인터페이스 제공, 서비스 제공
         6. 표현(presentation) 계층: 정보를 교환하며 데이터를 인식함, 압축과 암호화
         5. 세션(Session) 계층: 세션 연결 지원, 시스템들 사이 상호작용 관리
         4. 전송(Transport) 계층: 프로세스 사이 데이터 전송 지원(세그먼트)
         3. 네트워크(Network) 계층: 패킷을 여러 네트워크를 통해 올바른 경로로 전달(패킷)
         2. 데이터링크(Data link) 계층: 물리 계층으로 데이터를 전송하는 과정에서 오류를 감지하며 오류가 발생하여 데이터가 분실됐을 때 재전송이 가능함(프레임)
         1. 물리(Physical) 계층: 비트 흐름을 전송하기 위해 필요한 기능 조정(비트)

## 7. 웹 역사 및 HTML
    7-1. 인터넷과 웹
         ● 인터넷 안에 FTP와 이메일 등의 기술과 함께 웹이 포함되어 있음
         ● ex) 인터넷 - 운영체제/웹 - 애플리케이션
         ● 인터넷: 1960년대 등장하여 전세계 네트워크망으로 발전
         ● 웹: HTML언어로 만들어진 웹페이지를 컴퓨터끼리 서로 주고 받을 수 있는 서비스로 1990년대에 등장
         ● 팀 버너스 리: 월드 와이드 웹(WWW) 창시자
                        웹 브라우저와 웹서버를 연결하여 데이터를 주고 받고 웹페이지를 생성하는 것이 가능, HTTP통신규약이 사용됨
                        웹페이지 제작에 관한 모든 정보를 공유하여 외부 개발자도 프로젝트에 참여할 수 있게함
                        개방과 공유를 통해 WWW는 빠른 속도로 성장
         ● CERN: 스위스에 위치한 유럽입자물리연구소로 월드 와이드 웹을 개발한 기관

    7-2. HTML(Hypertext Markup Language)
         ● 웹브라우저<->웹서버
         ● 웹브라우저가 웹서버에 요청, 웹서버가 HTML로 응답
         ● Hypertext: 문서와 문서가 링크로 연결된 문서시스템
         ● 여러 문서와 문서가 연결(링크)된 하나의 거대한 정보 덩어리 = 웹
         ● 링크는 HTML의 본질, HTML은 웹의 중심
         ● Markup Language: 사람과 웹브라우저가 읽을 수 있는 언어
         ● 태그: 시작태그와 끝태그 안에 있는 내용을 콘텐츠라고 함

* 기본 HTML 구조

![스마디 5주차(html메모장)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/7450a23b-2b9f-45ed-9e18-d4aabb6a0c2e)
![스마디 5주차(html)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/08200228-0670-4f17-bf14-7ad65c8d791a)

[참조 영상1](https://youtu.be/nCs6IJJbuuI?si=x9FugU6eiJiB4WXQ)

[참조 영상2](https://youtu.be/nCs6IJJbuuI?si=x9FugU6eiJiB4WXQ)

## 8. ESP32의 Wi-Fi API
    8-1. ESP32 Wi-Fi 네트워크 or 인터넷에 연결 -> ESP32에서 웹 서버를 실행하여 웹페이지 제공
    8-2. ESP32의 Wi-Fi API 제공 기능
         ● Station 모드(STA 모드 or Wi-Fi Client 모드): 기존의 Wi-Fi 네트워크에 Client로서연결
         ● AP 모드(소프트-AP 모드 or 액세스 포인트 모드): 다른 장치들이 ESP32의 Wi-Fi 네트워크에 연결되어 통신
         ●보안 모드: WPA2 및 WPA3와 같은 다양한 보안 모드를 지원
         ●액세스 포인트 스캔: 주변 네트워크에 대한 정보(SSID, 신호 강도, 보안 설정 등)를 수집

    8-3. 간단한 웹 서버 구현 실습1

```
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "zineeh";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "SMARTDEVICE24";     // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}
```
* 실행 화면

![스마디 5주차-1](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/ae32d97b-9494-4ab8-8cce-8eec1c5a31fa)

    8-4. 실습1 응용(글씨 폰트, 색깔, 스타일 변경)
    ● Hello from ESP32! -> 사이즈: 32, 폰트: arial, 색상: green으로 변경
    ● Week 5 Smart Device -> 사이즈: 24, 폰트: serif, 색상: pink로 변경

* 수정 코드

```
void handleRoot() {
  String page1 = "<!DOCTYPE html> <html> <body> <p style = 'font-size:32px; font-family:arial; color:green;'>Hello from ESP32!</p> <p style = 'font-size:24px; font-family:serif; color:pink;'>Week 5 Smart Device class</p> </script> </body> </html>";

  server.send(200, "text/html", page1);   // 
}
```

* 실행 결과

![스마디 5주차-응용결과](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/79b3afc9-7813-42b0-aca7-f66b1ee22a14)

* 참고 자료

[아두이노 HTML 웹페이지 만들기](https://github.com/kdi6033/arduino/tree/master/1-36-Arduino%2BHtml)

    8-5. 아이폰 와이파이 연결 오류시 해결방안
    ● 호환성 최대화를 활성화

<img src="https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/ec26cbd5-e7e1-4551-a92e-f86524513bae" width="450px" height="300px"></img><br/>









         

