# ESP 토양 습도 센서를 활용한 실습
## 1. 학습 목표
    1-1. 카카오톡으로 토양센서값 전송

## 5. 토양센서 실습 1
    5-1. Arduino IDE 시리얼 모니터에 토양 센서 값 출력하기
    5-2. 실습 준비물: ESP32, ESP32 확장 실드, 토양 습도 센서, 점퍼 케이블
    5-3. 센서 값 해석: 0 ~1500 건조한 토양 / 1500~2000 정상 / 2000이상 물 속

* 실행 코드
```
const int soilSensorPin = 34;
 void setup(){
 Serial.begin(115200);
 }
 void loop(){
 Serial.print("토양습도센서값:");
 Serial.println(analogRead(soilSensorPin));
 delay(1000);
 }
```

* 실습 결과
* 1분 단위로 센서 값이 출력되는 것을 확인 가능

![14주차(실습1, 1분 단위)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/3ce5cb61-d4d2-452f-9bd3-eab04d33a497)

## 6. 토양센서 실습 2
    6-1. 실습 1에서 시리얼 모니터로 확인한 센서 값을 카카오톡으로 전송받기

* 카카오톡 개발자 사이트 가입 및 애플리케이션 추가

![14주차](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/cf3c167b-df26-4223-8f14-a3aba0df87c5)

![14주차-1](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/17b813ed-a9b6-4b25-99b9-63b833727836)

* REST API 키 복사

![14주차-2](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/b42116b3-ae9c-4d29-b64c-a3fbfe6feccd)

* Web 플랫폼 등록 및 로그인 활성화

![14주차-3](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/bb625f94-f62b-466b-84da-4ea3f3e354f7)

![14주차-4](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/33b1a6b7-d8bc-487c-9336-3f6057a8191a)

![14주차-5](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/b3d9bd44-a2e7-4115-b30a-f1209663e819)

* Access 토큰 발급
* Redirect URI로 인가 코드 전달받고 code = 이후의 값 복사

![14주차-6](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/9b9446d7-02e1-46cb-bb69-c945cd21febd)

* 명령 프롬프트에 아래 명령어 입력 후 access_token, refresh_token 발급받기
* client id에 REST API 키 입력, code에는 위에서 복사한 값 입력
* curl -v -X POST "https://kauth.kakao.com/oauth/token" -H "Content-Type: application/x-www-form-urlencoded" -d "grant_type=authorization_code" -d "client_id= " --data-urlencode "redirect_uri=https://www.example.com/oauth" -d "code= "

![14주차-7](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/6fe18d18-b1c6-4cce-aa2c-46d4f3eefb60)

* 명령어 입력 후 발급받은 access token, refresh token 실행 코드에 입력
* 실행 코드
```
#include <WiFi.h>
#include <HTTPClient.h>

const char *ssid = "zineeh";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char *password = "SMARTDEVICE0608";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = " "; 
String access_token = " ";
String refresh_token = " ";

#define MsgSendInterval 3600 // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;  //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34; // 토양 습도 센서 핀

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }
  Serial.print("\nConnected to WiFi : ");
  Serial.println(WiFi.localIP());
}
void loop() {
  if (timeout++ > MsgSendInterval)  // 1시간(60 * 60)에 1번씩 전송
  {
    if (isAccessTokenExpired() == true) { //access token 만료 여부 확인
      if (update_access_token() == false) { // access token 재발급
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);//토양 센서값 읽기
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
String extract_string(String str, String start_string, String end_string) {
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;
/*
curl -v -X GET "https://kapi.kakao.com/v1/user/access_token_info" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}"
*/
  if (!http.begin("https://kapi.kakao.com/v1/user/access_token_info")) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);

  int httpCode = http.GET();

  // httpCode will be negative on error
  if (httpCode > 0) {
    // file found at server
    if (httpCode == HTTP_CODE_OK) {
      String payload = http.getString();
      Serial.println(payload);
      String expireT = extract_string(payload, "\"expires_in\":", ",");
      Serial.println(expireT.toInt());
      if (expireT.toInt() > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n", http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;
  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /*
   template_object={
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
    */
  String data = String("template_object={") + 
                String("\"object_type\": \"text\",") + 
                String("\"text\": \"") + String("토양 센서 값 :") + 
                String(sensorValue) +  //토양 센서 값
                String("\",\"link\": {}}"); //link가 없으면 오류메세지 받음
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
  }

  http.end();
}

/*
curl -v -X POST "https://kauth.kakao.com/oauth/token" \
 -H "Content-Type: application/x-www-form-urlencoded" \
 -d "grant_type=refresh_token" \
 -d "client_id=${REST_API_KEY}" \
 -d "refresh_token=${USER_REFRESH_TOKEN}"
*/
bool update_access_token() {
  HTTPClient http;
  bool retVal = false;

  String url = "https://kauth.kakao.com/oauth/token";
  String new_refresh_token = "";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");
  int http_code;
  String data = "grant_type=refresh_token&client_id=" + rest_api_key + "&refresh_token=" + refresh_token;
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
    access_token = extract_string(response, "{\"access_token\":\"", "\"");
    new_refresh_token = extract_string(response, "\"refresh_token\":\"", "\"");
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (new_refresh_token != "") {
      refresh_token = new_refresh_token;
    }
    retVal = true;
  } else {
    retVal = false;
  }
  http.end();
  return retVal;
}

```

* 실습 결과
* 1시간 단위로 토양 센서 값이 카카오톡으로 전송되는 것을 확인

![14주차(실습2, 1시간 단위)](https://github.com/JINEEH/SmartDevice_JinHee/assets/100738657/79885736-1365-4d38-8805-25625f883f2d)
