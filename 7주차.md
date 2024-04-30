# ESP32에서 웹서버 구현 2차시
## 1. 학습 목표
    1-1. LED와 DH11 온습도 제어

## 2. LED 제어 웹서버 구현 실습
    2-1. <ESPAsyncWebSrv> 라이브러리 설치
    2-2. 보드매니저에서 ESP32를 2.0.11로 다운그레이드

```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

// Replace with your network credentials
const char* ssid = "zineeh";
const char* password = "SMARTDEVICE0417";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```
* [LED 제어 실습 결과](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/6b6810ee-d43f-4d98-bf20-53dc13055c44)

## 3. DH11 온습도 제어 웹서버 구현 실습
    3-1. <DHT sensor library by Adafruit> 라이브러리 설치
    3-2. 준비물: ESP32, ESP32 확장 실드, DH11 센서 모듈
    3-3. 연결 핀번호: 18번

```
#include <DHT.h>

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}

```
* DH11 온습도 제어 실습 결과 1

![7주차 5-3예제](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/b7307b94-42c0-4d76-9e85-5e6a09b66940)

* DH11 온습도 제어 실습 결과 2(온도에 변화를 줬을 때)
* 처음 연결했을 때보다 온습도가 상승한 것을 확인할 수 있음

![7주차 5-3예제2](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/570568fa-1d95-4248-8914-698d249fa33e)

## 4. DH11 온습도 표시 웹서버 구현 실습

```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "zineeh";
const char* password = "SMARTDEVICE0417";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}
```
* DH11 온습도 표시 웹서버 구현 실습 결과 1

![7주차 5-4](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/abf6b39d-f0d6-48ee-b48f-e5adbd93d1f3)

* DH11 온습도 표시 웹서버 구현 실습 결과 2(온도에 변화를 줬을 때)
* 처음 연결했을 때보다 온습도가 상승한 것을 확인할 수 있음

![7주차 5-4예제2](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/05f44308-cb93-4f3f-94a3-05e41b834c3f)

** 추가 실습 1(람다함수 사용)
- 웹 브라우저를 통해 각 경로로 접속하여 GPIO 핀의 상태를 제어할 수 있으며, 웹 페이지는 이 상태 변경을 반영하여 text/plain 사용자에게 표시
```
#include <WiFi.h>
#include <ESPAsyncWebSrv.h>
#include <AsyncTCP.h>

const char* ssid = "zineeh";          // WiFi 네트워크 이름
const char* password = "SMARTDEVICE0417";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);   // GPIO 핀을 출력으로 설정
  digitalWrite(output2, LOW); // 초기 상태를 LOW로 설정

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("연결된 WiFi 네트워크: ");
  Serial.println(WiFi.SSID());
  Serial.print("IP 주소: ");
  Serial.println(WiFi.localIP());

  // 루트 경로 설정
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
    String message = "GPIO 2 현재 상태: " + output2State;
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    String message = "GPIO 2 변경됨: ON";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    String message = "GPIO 2 변경됨: OFF";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}
```
![7주차 카톡예제1](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/45fac6a3-d276-49cd-8260-64776de5bb3a)
![7주차 카톡예제1-2](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/4c0b5c09-6e22-4e0b-94d5-ad54a9362b06)

** 추가 실습 2(람다함수 사용 X)
```
#include <WiFi.h>
#include <ESPAsyncWebSrv.h>
#include <AsyncTCP.h>

const char* ssid = "zineeh";          // WiFi 네트워크 이름
const char* password = "SMARTDEVICE0417";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void handleRoot(AsyncWebServerRequest *request) {
  String message = "GPIO 2 현재 상태: " + output2State;
  request->send(200, "text/plain", message);
}

void handleGpioOn(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 ON");
  output2State = "on";
  digitalWrite(output2, HIGH);
  String message = "GPIO 2 변경됨: ON";
  request->send(200, "text/plain", message);
}

void handleGpioOff(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 OFF");
  output2State = "off";
  digitalWrite(output2, LOW);
  String message = "GPIO 2 변경됨: OFF";
  request->send(200, "text/plain", message);
}

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);
  digitalWrite(output2, LOW);

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("연결된 WiFi 네트워크: " + String(ssid));
  Serial.println("IP 주소: " + WiFi.localIP().toString());

  // 루트 경로 설정
  server.on("/", HTTP_GET, handleRoot);

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, handleGpioOn);

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, handleGpioOff);

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}
```


## 5. IP(Internet Protocol)
    5.1 사설IP: 특정기관(학교, 직장 등)에서 사용되는 내부(로컬) 네트워크
    5-2. 공인IP: 외부에서 접근 가능한 공개형 IP
    5-3. 공유기: 홈라우터, 와이파이와 안테나를 갖춘 무선 단말 기능, 공인IP
                 - 하나의 통신사 회선에 각각의 여러 컴퓨터(사설IP)를 연결하여 비용부담을 줄이는 것과 동시에 인터넷 사용 가능
    5-4. 문제점: 공인IP가 공유기에 할당되어 있으면 각각의 사설Ip 컴퓨터에 접속할 수 없음(가정용은 가능하나 학교 or 직장은 어려운 환경)
    5-5. 해결방안: 포트포워딩을 통해 접속
                 - 컴퓨터 네트워크에서 패킷이 네트워크 게이트웨이(라우터, 방화벽)를 가로지르는 동안 하나의 IP주소와 포트 번호의 결합의 통신 요청을 다른 곳으로 패스하는 네트워크 주소 변환 방법
                 - 사설IP 컴퓨터로 패스 -> 공유기 관리자로 들어가 IP에 해당하는 80번 포트로 넘김 -> 공유기를 경유하여 웹서버가 설치되어 있는 컴퓨터에 도달 가능(사설IP)
                 - HTTP프로토콜로 연결(포트 번호인 80은 생략 가능함, 자동으로 80포트로 연결)
                 - Mac은 8080 포트로 연결
                 - 80 포트 or 8080 포트를 통해 HTTP(웹서버) 요청 가능
    5-6. 공유기에서 포트포워딩 설정
         - 공유기를 제어할 수 있는 관리자에 접속
         - 통신사와 계약한 케이블 WAN에 연결하여 공인IP 부여받음
         - 서버가 설치되어 있는 컴퓨터(사설IP) LAN1에 연결
         - 192.168.01 IP주소 입력(공유기 설정에 IP주소는 달라질 수 있으나 대부분 192.168.01을 사용)
         - 관리도구에서 패스워드 입력(초기 입력시 기본 ID, PW 입력)
         - 고급설정에서 NAT 라우터 관리 -> 포트포워드 설정
         - 포트포워딩(웹서버 컴퓨터의 사설IP주소를 알아야 함)
         - 현재 접속된 PC의 IP주소 설정 또는 (cmd -> ipconfig -> 인터넷 프로토콜 설정 확인, 이더넷 어댑터 이더넷 확인 IPv4 주소 확인) 외부 포트와 내부포트(공유기와 통신사가 연결되어 있는 것이 외부, 공유기와 웹서버 컴퓨터가 내부) 추가 
         - index.php하면 웹접근 가능
    5-7. 사설IP 장점
         - 한정된 공인IP 하나만으로도 여러대의 컴퓨터 사용 가능(하나의 공인IP와 여러 사설IP 연결)
         - 공유기 안쪽에 숨어있는 구조로 불필요한 외부접근을 막을 수 있다는 보안적 장점이 있음

## 6. NAT(Network Address Translation)
    6-1. 의미: 공인 IP주소를 사설 IP주소로 바꿔주는 데 사용하는 통신망의 주소 변환(네트워크 주소 변환)
![스크린샷 2024-04-19 235217](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/30aca259-817f-4cbe-8e1f-473fbacc0552)

## 7. 포트(PORT)
    7-1. 의미: 컴퓨터와 컴퓨터 또는 컴퓨터와 다른 장치(프린터, 마우스 등)을 연결하는 하드웨어 인터페이스
         - 중앙 처리 장치와 주변 장치가 통신하는 데 사용하는 컴퓨터의 연결하며 전용 회선, 모니터와 같은 주변 장치와 연결

## 8. 동기/비동기 방식
    8-1. 동기 방식: 요청과 결과가 동시에 일어남, 순차적이지만 여러 요청을 동시에 처리할 수 없음
    8-2. 비동기 방식: 1개의 요청에 따른 처리를 완료하지 않아도 또 다른 요청에 대한 처리 가능, 여러개의 요청을 동시에 수행 가능하나 속도가 떨어짐

## 9. 참고 자료
* [DH11 온습도 제어 관련 참고 영상 1](https://youtu.be/-OO0jSmnGUI?si=Cbc4evQx21g8PfN7)
* [DH11 온습도 제어 관련 참고 영상 2](https://youtu.be/e10dHVRLWZk?si=Br13k92Rs5SDirZt)