# Firebase & 빛 센서 실습
## 1. 학습 목표
    1-1. Firebase를 이용하여 데이터 저장 및 활용

## 2. Firebase
    2-1. 웹 어플리케이션을 빠르고 쉽게 사용 가능하며 다양한 기늘을 활용할 수 있음
         - 데이터베이스를 무료로 사용 가능
         - 데이터 보안과 관련된 인증기능(ex: 이메일, SNS 로그인)과 실시간 데이터베이스 클라우드 방식 사용 가능
         - 사용자 or 디바이스에서 입력된 데이터를 공유(파일 업로드 공유 기능) 가능
         - 데이터 자동 분석 기능
         - 메시징 기능과 백업과 관련된 스토리지 기능
         - 데이터 저장/공유/분석/보안/백업

### 2-2. Firebase 설치 방법
* 구글 아이디로 로그인 후 프로젝트 만들기 실행
![11주차 Firebase-1](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/5de48409-514a-455c-bf19-db245afb8522)

* 프로젝트 이름 <ESP32-LED> 입력 후 빌드->Realtime Database->데이터베이스 만들기
<img src="https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/8254ee05-22e2-49d3-97ad-d6aedcc52378" width="400" height="500"/>
<img src="https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/537f6255-a71b-4705-9ad8-4a478fe3b2db" width="400" height="500"/>
<img src="https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/377408f3-a37d-4baa-b88e-db3637fbc650" width="400" height="500"/>
<img src="https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/7c09b026-eaa7-4a68-ba97-44cae8ae565a" width="400" height="500"/>

* 데이터베이스 서버의 위치(미국) 및 테스트 모드 설정 후 데이터베이스 URL 복사 및 읽기, 쓰기 규칙 설정

![11주차 Firebase-6](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/14f495ca-b27e-46cd-99a9-a137fe311f9b)
![11주차 Firebase-7](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/28cc6bd8-69d5-4db2-a1b3-e73ebb7187b5)

* 빌드->AUthentication 이동 후 시작하기

![11주차 Firebase-8](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/eac73059-37d2-4460-9def-3b06fe95b7a0)

* 익명 방식 선택 후 사용 설정 On

![11주차 Firebase-9](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/a2304fec-4070-453f-8dfd-f7eaff919235)

* <프로젝트 설정>에서 웹 API 키 확인 및 복사

![11주차 Firebase-10](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/b5355138-632c-44fa-8f7f-e211e27db27b)

## 3. Firebase를 활용한 ESP32 내장 LED 실습

* <Firebase ESP32 Client by Mobizt> 라이브러리 설치

![11주차 7-1(1)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/ac75fcbc-1a76-41ee-bf4a-1d2dbe5ae109)

* 실행 코드
```
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```
* 실습 결과

https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/ce145bcc-712f-4414-8c50-8b2935e786d4

## 4-1. Firebase를 활용한 빛 감지 센서값 읽기
* 준비물: ESP32, ESP32 확장 실드, 초음파 센서, 점퍼케이블 3개
* 실행 코드

```
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```
* 실습 결과
* 4초에 빛 증가, 14초에 빛 감소로 인한 변화 확인

https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/486c2c49-419c-4285-a66d-7b63d1111345

## 4-2. Firebase를 활용한 빛 감지 센서값 데이터 로깅
* ESP32의 타임스탬프를 사용하여 Firebase 실시간 데이터베이스에 데이터 로깅하기
* 실행 코드

```
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-6265e-default-rtdb.firebaseio.com/"  //"https://esp32-light-sensor-49d0d-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyDv0Uh_reGxqHVqVVLm8kGGaP1KFIkC0io"  //"AIzaSyDpwhvYS26vq2UowbTusA502vJucotAPMI"
#define WIFI_SSID "zineeh"
#define WIFI_PASSWORD "SMARTDEVICE0516"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = "AIzaSyDv0Uh_reGxqHVqVVLm8kGGaP1KFIkC0io";

  // RTDB URL 할당 (필수)
  config.database_url = "https://esp32-led-6265e-default-rtdb.firebaseio.com/";

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```
* 실습 결과
<img src="https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/d2cc757a-3de8-421c-b6d2-1a229741c942" width="800" height="500"/>

## 4-3. Firebase를 활용한 빛 감지 센서값 변화량 실시간 확인
*  <ESP32-LIGHT-SENSOR> 프로젝트 생성 후 앱(Light-Sensor-Web-App) 등록 및 script 복사
* 실행 코드
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
    // 웹 앱의 Firebase 구성
    const firebaseConfig = {
        apiKey: "AIzaSyDv0Uh_reGxqHVqVVLm8kGGaP1KFIkC0io",
        authDomain: "esp32-led-6265e.firebaseapp.com",
        databaseURL: "https://esp32-led-6265e-default-rtdb.firebaseio.com/",
        projectId: "esp32-led-6265e",
        storageBucket: "esp32-led-6265e.appspot.com",
        messagingSenderId: "442137904366",
        appId: "1:442137904366:web:f185f9518c565f4d261fff"
    };

    // Firebase 초기화
    firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    const auth = firebase.auth();
    const db = firebase.database();
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```
* 실습 결과
* 실시간으로 변화하는 데이터 그래프(데이터 분석 기능 구현)
* 빛의 정도가 가장 높았던 시간과 수치값 확인 가능
![11주차 7-4(3)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/de3ab31f-b1f6-42b1-b825-49ec0518683a)

## 4-4. 4-3 실습을 기반으로 한 Firebase 웹 호스팅
* Firebase 웹 앱을 url을 통해 조회 가능
* <https://firebase.google.com/docs/cli?hl=ko> 에서 CLI 설치 및 프롬프트 사용

![11주차 7-4-1](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/2dda30e5-422c-42de-81cc-b1bcc144f518)

* <firebase projects:list> 명령어 실행 후 프로젝트 리스트 확인
![11주차 7-4-1(2)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/433921fa-43b5-485e-9d99-a5377b4e4242)

* <firebase init> 명령어 실행 후 프로젝트 및 hosting 설정

![11주차 7-4-1(3)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/4588940b-1131-42cf-bca1-8394b0de6282)

* <firebase deploy> 명령어 실행 후 웹 앱 호스팅 시작

![11주차 7-4-1(4)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/93e0325c-a2d9-4054-85fe-ca1c26bb7717)


* 실습 결과
* 복사한 url을 브라우저에 입력하면 실시간으로 빛 센서 값을 모니터링 가능

![11주차 7-4-1(5)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/592c66d9-177b-4d84-85ac-ea11ea9ecc36)

* 애플의 safari에서도 확인 가능
![11주차 7-4-1(6)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/f21709d5-cc80-4a84-af2e-1ef6615fdf2a)

## 5. 빛 센서
    5-1. 포토TR: 포토다이오드의 PN 접합을 베이스-이미터 접합에 이용한 트랜지스터로 빛에너지를 전기에너지로 변환
         - 빛의 세기에 따라 흐르는 전류가 변화하는 광기전력 효과를 이용함
         - 광전류를 트랜지스터를 이용하여 증폭시킴
         - pnp형(게르마늄 사용), npn형(실리콘 사용)
         - 포토TR은 포토다이오드보다 빛에 더 민감하지만 반응 속도는 더 느림

    5-2. 포토다이오드: 광기전력 효과형 다이오드에 외부회로를 접속하여 빛을 비춰 광전류를 꺼내는 센서
         - 광신호를 전기신호로 변환

    5-3. CDS: 조도 센서(황화 카드뮴 광센서)이며 빛의 양에 따라 저항값이 변화(빛의 세기가 셀수록 저항이 작아짐)하는 광 가변저항
         - 광센서 중 가장 간단하고 저렴하여 일상생활에 많이 쓰임

## 6. 참고사항
* [조도센서 참고 블로그](https://blog.naver.com/liebe2460/223275692678)
* [4-4 실습 프롬프트 로그인 오류시 해결방안(.cache\firebase 폴더 삭제 및 여러 방안)](https://stackoverflow.com/questions/61923704/how-to-solve-firebase-cli-error-on-start-up#comment113734782_61923704)










