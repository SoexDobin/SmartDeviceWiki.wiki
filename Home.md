# 한세 23년도 스마트디바이스 실습 위키 정리 공간

* Home ->> 전체 내용 정리

<br>

<br>

* Pages ->> 각 주차별 분리 정리

<br>

<br>

---


# 🐝스마트디바이스 실습 2주차

### 브래드 보드와 LED의 특성
- 발광 다이오드(LED) : 긴 다리가 +극, 짧은 쪽이 -극을 가진다.
- 브래드 보드 : 가외의 +, -극은 각 세로 구간마다 서로 공유되며, 안의 보드는 가로 줄마다 공유된다.

### [실습] 내부 LED 점등하기
```c
int ledpin = 2; // 내부 핀 번호 담은 변수 생성 및 초기화

void setup() {
  pinMode(ledpin, OUTPUT); // --
}

void loop() {

  digitalWrite(ledpin, HIGH); // esp32에 5v 전압 주기
  delay(1000);
  digitalWrite(ledpin, LOW); // esp32에 0v 전압 주지 않기
  delay(2000);
}
```

* **[실습 결과 영상 보러가기](https://user-images.githubusercontent.com/56966606/224246496-102febcd-20de-4207-82f1-182caf3006ee.mp4)**

* **문제 직면과 해결 과정**
1. ``` int ledpin = 2;```를 통해서 접근할 내부 LED핀의 핀번호를 가져오려해야 근본적으로 핀을 제어할 수 있다.

2. ```digitalWrite()``` 함수에서 인수 "HIGH"과 "LOW"는 전압을 주는 세기를 나타낸다. LOW로만 설정할 경우 연결이 되어있어도 절대로 점등되지 않는다.

<br>

---

<br>

# 🐝스마트디바이스 실습 3주차

### 프로세서 종류와 특징

* MPU(Microprocessor Unit) : 마이크로프로세서를 가진 반도체 칩으로, 주로 단일 응용 프로그램을 실행하기 위한 범용 컴퓨팅 기기.

* MCU(Microcontroller Unit) : MPU와 비슷하지만 내장된 주변장치(디지털 입/출력, 타이머, ADC. 시리얼 통신 등)와 함께 작은 임베디드 시스템에 사용된다.

* Soc(System on a Chip) : 하나의 칩 안에 CPU, 주변장치, 메모리, 네트워크 인터페이스 등의 여러 하드웨어 시스템을 통합한 솔루션. 모바일 기기나 iot장치 등의 임베디드 시스템에서 사용된다.

* AP(Application Processor) : 모바일 기기나 테블릿 PC같은 멀티미디어 장치에서 사용되는 프로세서. 주로 다양한 응용 프로그램을 실행하기 위한 범용 컴퓨터 기기.

### ESP32 보드 핀맵 구성
![image](https://user-images.githubusercontent.com/56966606/225850157-7bba9518-b29e-4c9b-9795-b751dfe327bf.png)

### [실습] 외부 LED 점등하기
```c
int ledpin = 22;

void setup() {
  pinMode(ledpin, OUTPUT);
}

void loop() {

  digitalWrite(ledpin, HIGH);
  delay(300);
  digitalWrite(ledpin, LOW);
  delay(200);
}
```

* **[실습 결과 영상 보러가기](https://user-images.githubusercontent.com/56966606/225850865-e7212a49-928b-41b4-bb78-438989da8a98.mp4)**

* **문제 직면과 해결 과정**

1. 저항은 +극 으로 이어지기 전 또는 -극으로 빠지면서 전류의 과소모와 낭비를 제어해준다.

<br>

---

<br>

# 🐝스마트디바이스 실습 4주차

* GPIO(General Purpose Input/Output) : 일반적인 마이크로 컨트롤러&프로세서에서 입/출력을 위한 디지털 핀. 이 GPIO를 통해 외부장치와 입력출력을 하고 컴포넌트 제어, 읽어오기를 가능케 한다.

* 직렬 연결 : 비트(Bit)를 한번에 하나씩 전송하는 방식. 데이터 전송이 느리지만 송출할 데이터의 수가 적고, 케이블의 길이가 길어지는 경우에 유리합니다. 예를 들어, USB 케이블은 직렬 전송 방식을 사용합니다.

* 저항 : 도체에서 전류의 흐름을 방해하는 정도를 나타내는 물리량.

### 실습 유의점 
*  LED를 직렬 연결하면 한 개의 제어 핀으로 여러 개의 LED를 제어할 수 있습니다. 여러 개의 LED가 일렬로 연결되어 있기 때문에, 제어 신호가 각 LED에 차례로 전달한다. 또한, LED를 직렬 연결할 때는 각 LED에 일정한 전압과 전류를 공급해야 합니다. 전체 전압과 전류를 측정하고, 각각의 LED에 맞는 저항을 선택할 수 있다. 따라서 회로를 단순화하고, 제어 핀의 수를 줄이기 위함이다.

* 자항을 330에서 120옴으로 변경시 일어나는 점 : 옴 수가 작아 질 수록 전달되는 전류량이 많아지는데 이로인해 공급받을 수 있는 도체의 전력량이 초과되어 수명이 극도로 줄어들거나 파손될 수 있는 위험이 있다.

### [실습] 외부 LED 2개 점등하기
```c
int ledRed = 23;
int ledGreen = 22;

void setup() {
  pinMode(ledRed, OUTPUT);
  pinMode(ledGreen, OUTPUT);
}

void loop() {
  digitalWrite(ledRed, HIGH);
  digitalWrite(ledGreen, HIGH);
  delay(300);
  digitalWrite(ledRed, LOW);
  digitalWrite(ledGreen, LOW);
  delay(200);
}
```

* **[실습 결과 영상 보러가기](https://user-images.githubusercontent.com/56966606/227450482-cc1ddd2c-7eea-472e-9d8d-85426b6baab6.mp4)**

* **문제 직면과 해결 과정**

1. LED를 2개를 점등 해야 하기에 저항을 2개를 사용해야 하는데 1개의 저항만을 사용하려 제어 하려했던 점이 문제가 되었다.   
**해결 과정**
   - 먼저 mm점퍼선으로 Ground를 제어할 브레드 보드로 가져오기.
   - 저항 두개를 각각의 빨강LED, 초록 LED -극과 그라운드와 연결해주어 해결했다.

### 저항을 직렬로 연결하는 이유
- 이오드는 한 방향으로 전류가 흐르고 정전압을 띠는 특성을 지니고 있다.<br>
발광 다이오드(LED) 또한 다이오드이기 때문에 저항처럼 전류에 비례하게 흐르는 것이 아닌 일정한 전압강하가 일어난다.

<br>

---

<br>

# 🐝스마트디바이스 실습 5주차

* Vcc: 회로에 공급되는 전압의 양의 극. "Vcc"는 "voltage at collector"의 준말로, BJT(양자극장 트랜지스터)에서 콜렉터로 공급되는 전압. 하지만 일반적으로는 전원 공급 전압을 나타내는데 사용.
* Dat: 데이터 전송을 위한 핀입니다. "Dat"는 "data"의 준말로, I2C 통신에서는 SDA(Serial Data) 핀으로, SPI 통신에서는 MOSI(Master Out Slave In) 핀으로 사용. 다른 프로토콜에서는 다른 핀 이름을 사용.
* Gnd: 회로의 양극과 음극 사이의 전위차가 0V가 되는 지점으로, 전하를 받아들이는 접지. "Gnd"는 "ground"의 준말로, 회로에서 0V를 나타내는 핀.

**실습에 사용될 센서**  
* DHT11(Digital Humidity and Temperature Sensor) : 디지털 온/습도 센서, DHT11은 가장 저렴하게 구할 수 있는 DHT 시리즈 중 하나로, 온도 측정 범위는 0℃에서 50℃이며, 습도 측정 범위는 20%에서 80%이다. 출력 데이터는 디지털 신호로 40비트의 비트열 형태로 제공되며, 5V 전원과 3핀의 단순한 인터페이스를 가지고 있음.
* LCD(Liquid Crystal Display) : 액정 디스플레이, LCD는 액정이 전기적인 영향을 받아 광학적으로 바뀌는 특성을 이용하여 문자나 그래픽 등을 표시가 가능. 

### 실습 유의점
* 각 DHT11, LCD 센서들이 필요한 핀들을 따서 잘 연결 할 것.

### [실습1] DHT11 출력 
```c
#include "DHT.h" // DHT 라이브러리 불러오기
#define DHTPIN 13 // DHT11 센서의 데이터 핀을 아두이노의 13번 핀에 연결했다는 것을 설정
#define DHTTYPE DHT11 // 사용할 DHT 센서의 타입을 DHT11로 설정
DHT dht(DHTPIN, DHTTYPE); 
// DHT 라이브러리에서 제공하는 DHT 클래스 객체를 생성하고, DHT11 센서의 데이터 핀과 타입 정보를 전달

void setup() {
Serial.begin(9600);
dht.begin();
}

void loop() {
  Serial.print(F("Hum: "));
  Serial.print(dht.readHumidity());
  Serial.print(F(" % "));
  Serial.print(F("Temp: "));
  Serial.print(dht.readTemperature());
  Serial.println(F(" *C "));
  delay(2000);
}
```

* **[실습1 결과]**   

![hello](https://user-images.githubusercontent.com/56966606/229068808-6d1778c7-d4e0-4d4f-b075-8bc15cbe3313.jpg)

***

### [실습2] LCD “Hello World” 출력
```c
#include <LiquidCrystal_I2C.h>
int lcdColumns = 16; // LCD 화면의 열(column) 개수를 설정합니다.
int lcdRows = 2; // LCD 화면의 행(row) 개수를 설정합니다.
LiquidCrystal_I2C lcd (0X27, lcdColumns, lcdRows); 
// LiquidCrystal_I2C 라이브러리에서 제공하는 LiquidCrystal_I2C 클래스 객체를 생성하고, I2C 주소(0X27)와 LCD 화면의 열과 행 정보를 전달합니다.

void setup() {
lcd.init();
lcd.backlight();
}

void loop() {
lcd.setCursor(0,0);
lcd.print("Hello, World!");
delay(1000);
lcd.clear();

lcd.setCursor(0,1);
lcd.print("Hello, World!");
delay(1000);
lcd.clear();
}
```

* **[실습2 결과 영상 보러가기](https://user-images.githubusercontent.com/56966606/229069970-1b49e97d-c6e3-42a7-8500-8524f0cfcf6a.mp4)**

***

### [실습3] DHT11를 사용하여 온습도를 LCD에 출력 
```c
#include "DHT.h"
#define DHTPIN13
#define DHTTYPE, DHT11
DHT dht(DHTPIN, DHTTYPE);

#include <LiquidCrystal_I2C.h>
#include <Wire.h>
unsigned long delaytime;

void setup() {
  Seial.begin(9600);
  lcd.init();
  lcd.backlight();
  dht.begin();
}

void loop() {
  delay(1000);
  printValues();
}

void printValues() {
  lcd.setCursor(0, 0);
  lcd.print(F("Hum : "));
  lcd.print(dht.readHumidity());
  lcd.print(F(" %"));
  lcd.setCursor(0,1);
  lcd.print(F("Temp: "));
  lcd.print(dht.readTemperature());
  lcd.print(F(" *C"));
  delay(2000);
  lcd.clear();
}
```

* **[실습3 결과 영상 보러가기](https://user-images.githubusercontent.com/56966606/233547304-d4b9bf60-6eff-4da1-ac85-c22fbb6b4a54.mp4)**

* **문제 직면과 해결 과정**
1. 시리얼 모니터를 통해 온도, 습도 값을 구하려 했을 때 값이 NaN으로 뜨는 현상이 발생했다.  
**해결 과정**   
   - vcc와 gnd, dat 선을 esp32로부터 잘 따왔어야 하는데 핀이 한칸 씩 밀린게 탈이 났다.
   - gnd <-> gnd, vcc <-> IO13, dat <-> 3v3

2. LCD 연결 과정에서 라이브러리를 잘못 가져와 호환 문제로 구동이 안되었다.   
**해결 과정**   
   - 라이브러리를 가져오고 그 과정에서 라이브러리 안 요소를 잘 살펴보고 알맞은 함수를 가져와 사용하여 해결했다.

3. 실습 3번을 통해 코드와 선 연결은 잘 된 것을 확인했는데 LCD에 아무 것도 안 뜨는 현상이 발생했다.   
**해결 과정**   
    - 아두이노 IDE 최신버전 다운로드
    - TS 자료에 참고하여 호환 라이브러리 다운로드 및 라이브러리 최신화
    - 핀 확인 및 재 정렬과 DHT11 센서 교체
      + 위 과정을 거쳤음에도 안되다가 잘 작동되는 현상이 발생.
      + 센서 문제 이외에는 정답이 없다 판단하고 해결 과정으로써 마무리 했다.

<br>

---

<br>

# 🐝스마트디바이스 실습 6주차

**I2C**    
* 두 개 이상의 디바이스들 간에 직렬 통신을 하기 위한 통신 프로토콜
* 두개의 데이터 라인(SDA)와 클럭 라인(SCL)을 사용함
* SDA(Serial Data) : 데이터의 전송과 수신을 위한 라인
* SCL(Serial Clock) : SCL라인은 마스터 디바이스에서 생성되는 클럭 신호 데이터 전송 시간을 동기화 함

### 블루투스
* 블루투스의 무선 시스템은 [ISM] Industrial Scientific and Medical 주파수 대역인 2400~2483.5MHz를 사용
* ESP32 Dev Module은 블루투스 장치를 기본 내장하고 있다. 
* 내장된 블루투스는 라이브러리를 통하여 블루투스 2.0 클래식 또는 블루투스 4.0 BLE로 구분하여 사용 가능하다.
* 블루투스는 마스터&슬레이브로 엮임. 마스터와 슬레이브와의 동기화외에 슬레이브-슬레이브간의 통신은 불가하다.

### 실습 준비
* 본 실습은 연결 과정이 매우 중요한 실습
* SerialBT.begin()을 통해 블루투스로 볼 exp32 이름 지정
* 안드로이드 폰에 Serial Bluetooth Terminal 설치

![image](https://user-images.githubusercontent.com/56966606/233581148-65854bbb-89ea-46ce-baf1-25e98aff8dd2.png)

### [실습] 블루투스 클래식을 이용하여 외부 LED 점등
```c
#include "BluetoothSerial.h"     // 아두이노 기본 블루투스 라이브러리 헤더 선언
#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif
BluetoothSerial SerialBT;        // SerialBT 선언
#define LED2 22                    // GPIO22번에 연결
void setup() {
  Serial.begin(115200); //  더 빠른 연결을 위한 포트 115200 설정
  SerialBT.begin("LED_JW");  // 블루투스 연결시 이름이 LED_JW 라고 나온다.
  // 연결되면 시리얼 모니터에 출력된다.
  pinMode(LED2, OUTPUT);         // LED 번호와 출력 설정
}
void loop() {
  if (Serial.available()) {          // 데이터가 수신된다면
    SerialBT.write(Serial.read());  // Serial.read()가 읽어온 데이터 값을 블루투스 앱에 출력한다.
  }
  if (SerialBT.available()) {        // SerialBT에 데이터가 수신된다면
    char txt = SerialBT.read();      // txt에 수신된 데이터 값을 넣는다.
    Serial.write(txt);               // txt에 저장된 데이터를 출력
    if(txt == 'o'){                   // txt가 받은 값이 'o'
    
        digitalWrite(LED2, HIGH);    // LED를 점등
    }
    else if(txt == 'x'){              // txt가 받은 값이 'x'
        digitalWrite(LED2, LOW);     // LED를 소등
    }
  }
  delay(20);
}
```

* **[실습 결과 영상 보러가기](https://user-images.githubusercontent.com/56966606/233577377-b19ce1bd-5603-41fe-b671-c99d8d941977.mp4)**

* **문제 직면과 해결 과정**
1. 아이폰과 갤럭시의 운영체제 문제  
**해결 과정**   
   - 아이폰은 안드로이드폰과 다르게 블루투스2.0 클래식을 지원하지 않고 블루투스 4.0BLE만 지원함
   - 아이폰 사용자인 나로 써는 기존 블루투스 클래식 라이브러리를 가진 코드로는 제어가 불가능했다.
   - 그래서 안드로이드 핸드폰을 통해 터미널 및 디바이스 제어를 실시함

2. 라이브러리 문제   
**해결 과정**   
   - 아두이노에 있는 기본 BlutoothSerial 클래스를 모른체 아이폰 전용 BLE 라이브러리를 가지고 실험해봄
   - 예습된 사례가 적고 구동 방법에 큰 어려움을 겪어 안드로이드로 다시 하기로 결정함

<br>

---

<br>

# 🐝스마트디바이스 실습 8주차

## NodeRed
* 웹 기반 흐름 기반 서버 프로그래밍 오픈소스 도구 
* 텍스트, 스크립트 프로그래밍 보다 전반적인 흐름을 보기 편리함
* 제공되나 제작한 UI(데시보드)로 시각적으로 노드를 제어

## NodeRed 사용
* IoT 처럼 다양한 데이터 모델과 연결하여 웹으로 시각화 할수있게 보여지는 용도
* 라즈베리파이의 센서등을 시각화하는 용도로 개발
* 일반적인 웹 페이지 개발에도 사용

## NodeRed 편집기 3가지 구성

![image](https://user-images.githubusercontent.com/56966606/233591814-59492d2a-6468-4d45-99e4-4ca4eb42d39b.png)

1. Pallete : 사용 할수 있는 노드들이 나열되어 있고 그래그 하여 작업공간에 놓으면 노드가 사용된다.<br>
(여기서 노드 란 노드레드를 사용하기 가장 기초적인 것으로 노드끼리 이어 붙여서 하나의 기능, 모듈을 만들고 노드에 코딩을 하여 개발할수 있게 하는 것 입니다.)

2. 작업공간 : 주 작업 공간은 팔레트에서 노드를 끌어서 함께 연결하여 흐름(Flow)이 개발되는 곳입니다.<br>
작업 공간에는 상단에 탭 행이 있습니다. 흐름(Flow)이란 노드와 노드사이의 연결을 말합니다.

3. 정보창(사이드바) : 사이드 바에는 편집기 내에서 여러 유용한 도구를 제공합니다. 정보 및 디버그 콘솔을 볼 수 있습니다.

### [실습1] NodeRed "Hello Node-Red!" 디버그
1. **팔레트에서 inject노드와 debug노드 가져오기**
2. **inject노드와 debug노드 연결**

![image](https://user-images.githubusercontent.com/56966606/233593170-590e305b-390f-44be-94ec-5cbe211cb561.png)
* 1, 2번 과정

3. **inject노드에 속성 수정**

![image](https://user-images.githubusercontent.com/56966606/233593360-c0b0ca11-0fe2-4a4a-b8d3-0f68ac4152d4.png)
* 3번 과정

4. **배포(Deploy) 누르기**

![image](https://user-images.githubusercontent.com/56966606/233593514-1a03adf8-5589-4826-ad4f-d426c4ef0139.png)
* 4번 과정

5. **inject노드 클릭 및 콘솔 확인**

![image](https://user-images.githubusercontent.com/56966606/233593691-9ff57f67-b59f-44f4-bd54-646408475070.png)
* 5번 과정

<br>

---

<br>

### [실습2] NodeRed dashboard 가져다 쓰기

1. **정보창 -> 팔렛트 관리 -> 검색창에 node-red-dashboard로 새 노드와 Ui 가져오기**

2. **slider & gauge 노드를 가져와 연결**

![image](https://user-images.githubusercontent.com/56966606/233598109-e96a2bc4-883a-4056-af51-8bf8268f744f.png)


3. **정보창 dashboard로 결과 확인**

![image](https://user-images.githubusercontent.com/56966606/233596983-722112a7-35b1-4b1d-9225-460865752179.png)

### NodeRed 후기
- 에디터나 엔진같이 코드 작성과 개발자를 위한 도구는 많다. 그럼에도 NodeRed만의 시각적 요소로 스크립트를 표현하거나 UI통한 단순한 구성으로 풀어본   
유저 친화적인 프로그래밍은 신기했다.
서버 프로그래밍을 필두로 외적으로 매우 많은 강점을 가진 에디터 같다.<br>
 허나 이런 좋은 점도 있다면 안 그래도 복잡한 서버 프로그래밍과 IOT 데이터를 합쳐서 사용 가능한 이 복잡한 방식을 어떻게 풀어 나갈지 걱정이 되면서 기대가 된다.   
 공부해 가면서 더 많은 이해가 필요할 것 같다.

<br>

---

<br>

# 🐝스마트디바이스 실습 9주차

* **HTTP(HyperTextTransferProtocol) : 인터넷에서 데이터를 주고받기 위해 사용되는 프로토콜**
  - 클라이언트-서버 모델을 기반으로 동작 웹브라우저는 HTTP요청을 웹서버는 HTTP응답을 반환
  - Get(), Post() 메서드를 통해 데이터를 주고 받음
* **HTTPS(HyperTextTransferProtocolSecure) : HTTP 프로토콜을 기반으로 하는 보안 프로토콜**
  - SSL(Secure Sockets Layer) 또는 TLS(Transport Layer Security) 프로토콜을 사용하여 통신을 암호화하고, 데이터의 안정성과 보안성을 확보
* **REST API(RepresentationStateTransferAPI) : 웹의 장점을 최대한 활용하여 네트워크 아키텍처를 구성하는 방법**
  - REST API는 HTTP 프로토콜을 기반으로 하며, 데이터를 주고받는 API 디자인의 일종으로, 클라이언트와 서버 간의 통신을 위한 아키텍처 스타일
  - 자원(URI)을 통해 데이터를 고유하게 식별하고, HTTP Method(GET, POST, PUT, DELETE 등)를 통해 자원에 대한 행위를 정의
  - REST API는 HTTP Status Code를 통해 요청의 결과를 반환 & JSON, XML을 통해 데이터 주고받기도 가능

### **ThingSpeak : 온라인 호스팅 IOT플랫폼**
* 데이터를 처리 후 사용자들과 공유 가능한 플랫폼
* MathWorks에서 개발하였으며 오픈 소스로 제공되어 IOT 애플리케이션 개발에 도움을 줌
* ThingSpeak는 데이터를 수집하는 장치에서 HTTP, HTTPS, MQTT 및 REST API를 통해 데이터를 전송
* 오픈 소스 라이브러리와 클라이언트 인터페이스를 제공하기 때문에, 사용자는 ThingSpeak에서 제공하는 기능을 더욱 확장하고, 맞춤화하여 사용 가능

### 실습 유의점
* 일처리나 문제처리에 있어 각 파트를 나누어서(ex. 스크립트 파트, 회로 파트, 네트워크)<br>
 효율적으로 운영하고 문제 해결 방식의 복잡성을 최소화 해야한다.
* ThingSpeak 데이터 전송시 ```delay = 15000``` 설정할 것 무료 버전은 전송 속도가 많이 느림
* Mathworks에서 배포하는 ThingSpeak 라이브러리 적용 할 것

## [실습전] ThingSpeak채널 개설
![image](https://user-images.githubusercontent.com/56966606/235101606-992413de-192d-4937-9ec0-3794c53187d1.png)

### [실습] ThingSpeak 네트워크 통신하기
```c
#include "ThingSpeak.h"
#include <WiFi.h>

WiFiClient client;
const char* MY_SSID = " /// "; // 연결된 네트워크 이름
const char* MY_PWD = " /// "; // 연결된 네트워크 비밀번호

unsigned long ch_ID = /// ;   // 채널 아이디
const char* ch_Key = " /// "; // 채널 writeKey

void setup() {
  Serial.begin(115200);
  delay(10);
  initWiFi(); // 초기화
  ThingSpeak.begin(client); // 
}

void loop() { // 임의의 값 보내기
  Serial.println("in");
  int i;
  for (i = 0; i < 4; ++i){
    ThingSpeak.writeField(ch_ID, 1, i, ch_Key);
    delay(15000); // 많은 데이터를 한번에 보낼 이유가 없기에 delay
    Serial.println("update");
  }
}

void initWiFi() {
  WiFi.begin(MY_SSID, MY_PWD);
  // 네트워크 연결 대기 
  while(WiFi.status() != WL_CONNECTED) {  
    delay(500);
    Serial.println(".");
  }
}
```

* **문제 직면과 해결 과정**
1. write Key를 사용 해야 하는데 read Key를 사용하여 인식이 안됨   
**해결 과정**   
   - read Key는 채널의 내용을 읽어 올때 필요함으로 현재 사용할 필요가 없다.   
   - 현재 상황은 네트워크에 연결해 ThingSpeak의 채널 내용을 수정,변경함으로 write key를 사용해야 한다.
2. 일부 네트워크에서 접속이 안됨   
**해결 과정**   
   - 개인용 핫스팟을 이용하여 연결하였다.
   - 공용 와이파이 나 일부 AP의 경우 보안 문제인지는 모르겠지만 제한되는 것으로 인지했다.

### [실습결과] 로컬 내 시리얼 모니터로 실습결과 확인
![시리얼](https://user-images.githubusercontent.com/56966606/235099841-d550f3a5-fafd-4a3b-a69a-d8e25b7a2ab1.jpg)

### [실습결과] 네트워크로 연결된 채널 출력 결과 확인
![결과](https://user-images.githubusercontent.com/56966606/235099851-8b60bc1f-72a8-4e60-b422-ae9623a75d15.jpg)

<br>

---

<br>

# 🐝스마트디바이스 실습 10주차

## Http 통신 프로토콜

1. HTTP GET 요청 : 클라이언트가 서버에게 리소스를 요청하기 위해 사용됩니다. URL에 데이터를 첨부하지 않고 서버로부터 정보를 받아오는 역할을 합니다.
2. HTTP POST 요청 : 클라이언트가 서버로 데이터를 전송하기 위해 사용됩니다. POST 요청은 데이터를 요청 본문에 첨부하여 서버에게 전송합니다. 주로 폼 데이터나 파일 업로드 등에 사용됩니다.
3. HTTP PUT 요청 : 클라이언트가 서버에게 리소스를 생성 또는 갱신하기 위해 사용됩니다. PUT 요청은 요청 본문에 데이터를 첨부하여 서버에게 전송하며, 지정된 리소스를 대체합니다.
4. HTTP DELETE 요청 : 클라이언트가 서버에게 특정 리소스를 삭제하도록 요청합니다.

## [실습] ThingSpeak 채널에서 온도 습도 차트 띄우기
```c
#include "ThingSpeak.h"
#include <WiFi.h>
#include "DHT.h"

#define DHTPIN 23
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

WiFiClient client;
const char* MY_SSID = " /// "; // 연결된 네트워크 이름
const char* MY_PWD = "05190519"; // 연결된 네트워크 비밀번호

unsigned long ch_ID = /// ;   // 채널 아이디
const char* ch_Key = " /// "; // 채널 writeKey

void setup() {
  Serial.begin(115200);

  initWiFi(); // 초기화

  delay(10);

  dht.begin();

  ThingSpeak.begin(client); 
}

void loop() { // 임의의 값 보내기
  float t = dht.readTemperature();;
  float h = dht.readHumidity();;

  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.print(" °C, Humidity: ");
  Serial.print(h);
  Serial.println(" %");

  ThingSpeak.writeField(ch_ID, 1, h, ch_Key);
  ThingSpeak.writeField(ch_ID, 2, t, ch_Key);

  delay(2000);
}

void initWiFi() {
  WiFi.begin(MY_SSID, MY_PWD);
  // 네트워크 연결 대기 
  while(WiFi.status() != WL_CONNECTED) {  
    delay(500);
    Serial.println(".");
  }
}
```

## [실습 결과]
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/a4982901-b5d8-498c-a089-ceacc9e8fec0)

* **문제 직면과 해결 과정**
1. Field 2 Chart 가 습도 값을 안가져오는 에러가 발생함.
**해결 과정**   
   - 구글링을 통해서 아두이노 커뮤니티에서 업로드와 Thingspeak 사이트 최신화에 관하여 해결방안을 제시.
   - 위의 모든 방법을 사용하고 Channel Setting을 통해 필드 파트도 재정리 하여 해결했다.

<br>

---

<br>

# 🐝스마트디바이스 실습 11주차

## Node-Red에서 Flow의 개념
* Node-RED에서 Flow는 작업 흐름을 나타내는 개념. Flow는 노드(Node)와 노드 간의 연결(링크)으로 구성되며, 데이터의 흐름을 표현하고 제어할 수 있는 시각적인 표현.
* Node-RED는 시각적 프로그래밍 도구로, 웹 브라우저 상에서 흐름 기반 프로그래밍을 구성할 수 있는 환경을 제공.

## Node-Red에서 msg.payload
* Node-RED에서 msg.payload는 메시지 객체(msg)의 속성 중 하나입니다. msg.payload는 주로 데이터를 담는 역할을 합니다.
* Node-RED의 다양한 노드들은 msg.payload를 입력이나 출력으로 사용하여 데이터를 주고받을 수 있습니다. 그러므로 msg.payload를 이용하여 데이터를 조작하거나 다른 노드로 전달하여 흐름을 제어할 수 있습니다.

## 실습전 유의 사항
* Debug 노드는 우리가 실행할 노드들의 결과를 확인할 콘솔 노드로 생각하면 된다.

## [실습전] cmd로 Node-Red 실행
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/f595fbfc-fa2b-4f5b-8c69-09df52058917)

## [실습] Node-Red를 통한 내 컴퓨터 ip 네트워크 통신

#### 실습과정1. 1번 케이스의 노드들을 가져와 2번과 같이 연결 작업 실시
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/16f05058-6d19-491a-adf1-edad4dfc818b)

#### 실습과정2. http In 노드의 URL 설정
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/28322530-6c9a-4227-90bd-b839d0ae0b5c)

#### 실습과정3. function 노드의 코드로 msg.payload의 값을 temperature로 받아옴
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/d69907a1-66a8-4629-984f-23a68f38a5fb)

#### 실습과정4. text 노드의 Label로 출력할 내용을 보기쉽게 정리하고, value가 msg.payload 설정되어 있는지 확인
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/fa3b036f-0d26-47ca-bcf6-494c8ade1df4)

#### 실습과정5. cmd로 ```ipconfig```를 통해 자신의 네트워크 ip를 가져오고 아래와 같이 작성하여 자신의 Node-Red서버에 연결
```{자신의ip}:1880/{http in}?{text}={text에 들어갈 임의의 temperature 실수 값}```
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/2a9a72cd-f314-4ca9-a5fa-792e597a7fd9)

#### 실습과정6. 결과 값 확인
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/e7cfd114-4e6b-4d86-97a4-cc9512f60c07)

![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/b9a3acad-11b0-4abe-9fa6-ba13172962f5)
* Debug노드의 과정도 확인해주자.

* **문제 직면과 해결 과정**
1. 주소값만으로 인터넷에서 확인하려는 시도로 자신의 구성 요소를 제대로 파악하지 못했다.
**해결 과정**   
   - Node-Red에서의 결과 화면을 보기위해 DashBoard기능과 Debug 노드를 활용하는 법을 배웠다.
   - Debug 노드는 Node-Red를 실행중인 cmd에서도 확인이 가능하다.   

<br>

---

<br>

# 🐝스마트디바이스 실습 12주차

## URI URL의 이해
#### URI (Uniform Resource Identifier) : 리소스를 식별하는 고유한 주소를 나타내는 개념
* URI는 다른 리소스에 대한 식별자로 사용될 수 있음
* URI는 다음과 같은 형식으로 표현 : ``` scheme://authority/path?query ```
#### URL (Uniform Resource Locator): 리소스의 위치를 나타내는 형태의 URI
* URL은 특정 프로토콜을 사용하여 리소스에 접근할 수 있는 주소를 나타냄
* ```http://www.example.com/index.html```은 HTTP 프로토콜을 사용하여 ```www.example.com``` 서버의 ```index.html``` 파일에 접근하는 URL입니다.
#### 특징
* URI는 리소스를 고유하게 식별하기 위해 사용되며, URL은 리소스의 위치를 나타내어 리소스에 접근하는 데 사용됩니다.
* URI와 URL은 웹 뿐만 아니라 다른 응용 프로그램에서도 사용될 수 있습니다. 예를 들어, 파일 시스템 경로나 데이터베이스 식별자도 URI의 형태로 표현될 수 있습니다.
* URI와 URL은 웹 브라우저를 통해 웹 페이지에 접근하는 데 주로 사용됩니다. 웹 사이트의 주소를 입력하여 해당 웹 페이지에 접근하는 것은 URL을 사용하는 예입니다.

## TCP와 UDP 
#### TCP (Transmission Control Protocol) : 연결 지향적 프로토콜, 연결을 설정한 후 신뢰성 있는 데이터 전송을 보장하기 위해 사용됩니다.
* 신뢰성: TCP는 패킷 손실, 순서 변경, 중복 등의 문제를 감지하고 복구하기 위해 확인 응답, 재전송, 흐름 제어, 혼잡 제어 등의 메커니즘을 제공합니다.
* 순차적 데이터 전송: 데이터의 순서를 보존하여 수신측에 동일한 순서로 전달됩니다.
* 혼잡 제어: TCP는 네트워크의 혼잡 상태를 감지하고 전송 속도를 조절하여 네트워크 혼잡을 방지합니다.
* 보안성: TCP는 암호화와 데이터 무결성을 보장하는 기능을 제공하지 않으므로, 별도의 보안 계층을 구성해야 합니다.
* **웹 브라우징, 파일 전송, 이메일 등과 같은 신뢰성과 순차성이 중요한 응용 프로그램에 주로 사용**

#### UDP (User Datagram Protocol) : 비연결 지향적 프로토콜, 연결 설정을 필요로 하지 않고 단순히 데이터를 전송하기 위해 사용
* 비신뢰성: UDP는 데이터 전송의 신뢰성을 보장하지 않고, 패킷 손실이나 순서 변경 등의 문제를 해결하지 않습니다.
* 데이터 그램 전송: 각각의 UDP 패킷은 독립적으로 처리되며, 순서가 보장되지 않습니다.
* 속도: TCP에 비해 오버헤드가 적으므로 빠른 데이터 전송이 요구되는 실시간 스트리밍, DNS 조회 등에 주로 사용됩니다.
* **혼잡 제어 및 흐름 제어 기능이 없으며 추가 오버헤드가 없기 때문에 작은 크기의 패킷 전송에 적합**

## MQTT(Message Queuing Telemetry Transport) : (경량의 발행-구독) 메시징 프로토콜 특징
1. 경량성 : MQTT는 작은 패킷 크기를 가지고 있으며, 대역폭 제약이 있는 환경에서도 효율적으로 동작합니다.
2. 발행-구독 모델 :  MQTT는 작은 패킷 크기를 가지고 있으며, 대역폭 제약이 있는 환경에서도 효율적으로 동작합니다.
3. 유연성 : 실시간 푸시 알림, IoT(M2M) 통신, 센서 데이터 전송 등 다양한 용도에 적합합니다.
4. 내결함성 : 클라이언트가 네트워크 연결이 끊어졌다가 다시 연결되면, 브로커는 누락된 메시지를 보관하고 클라이언트가 다시 연결되었을 때 메시지를 전달합니다.

### 실습 유의점
* hivemq의 MQTT Broker는 포트번호 1883을 유지한다. (윈도우 마소는 8883)

## [실습] MQTT와 DHT11 온도 습도 내용 출력하기
```c++
#include <EspMQTTClient.h> // PubSubclient 라이브러리를 포함한 ESP32 MQTT Client 라이브러리
#include <DHT.h> //DHT11 라이브러리
#define DHTTYPE DHT11 // DHT 센서 타입 정의

DHT dht(23, DHTTYPE); //DHT 설정 dht( 핀, DHT 종류)

float temp1,humid1;
char temp[10]; // temp, humid 를 문자열로 합쳐서 전송하기 위한 변수 정의
char humid[10];

EspMQTTClient client(
" /// ", // 와이파이 SSID
" /// ", // 와이파이 PW
"mqtt-dashboard.com", // hivemq MQTT Broker 서버 IP
" /// ", // 클라이언트 이름
1883 // hivemq MQTT 포트번호
);

void setup()
{
Serial.begin(115200);
dht.begin();
client.enableDebuggingMessages(); // 직렬 출력으로 보낸 디버깅 메시지 사용
client.enableLastWillMessage("smartDeviceTopic/temp", "I am going offline");
}
void onConnectionEstablished(){
}
void loop() {
client.loop();
tempa = dht.readTemperature(); // 온도를 읽어서 tem에 저장
humida = dht.readHumidity(); // 습도를 읽어서 hum에 저장
sprintf(temp, "%.2f" ,dht.readTemperature()); // 소수점 값 과 함께 출력
sprintf(humid, "%.2f" ,dht.readHumidity());

Serial.print(F("Humidity : "));
Serial.println(humida);
Serial.print(F("Temperature : "));
Serial.println(tempa);

client.publish("smartDevice/temp", temp); // mqtt 메세지
client.publish("smartDevice/humid", humid); // mqtt 메세지
delay(15000);
}
```

## [실습 결과]
#### MQTT 메세지 대시보드 확인   
![화면 캡처 2023-05-19 163625](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/2067476c-3071-4bec-99c0-3b8ac08bc0ed)

#### 시리얼 모니터 MQTT 출력 확인
![화면 캡처 2023-05-19 163729](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/7314ddab-bbfc-4f61-b729-3a44084c532c)


* **문제 직면과 해결 과정**
1. 내 로컬 서버와 MQTT가 연결이 되지 않아 DHT11의 온도&습도 값이 출력되지않음.   
**해결 과정**   
  - 네트워크의 주파수와 대역폭에 따라 MQTT 연결이 불안정 하게 바뀌는 현상을 확인.
  - 기존 공유 네트워크와 IOS네트워크가 아닌 평소에도 호환성이 좋은 안드로이드 핫스팟을 통해 연결
  - 연결이 완벽하진 않지만 시리얼 모니터와 MQTT대시보드에서 출력되는 것을 확인

### 마무리
* MQTT주 강점은 적은 대역폭과 불안정한 네트워크 속에서도 정보를 잃지 않는 점이다. 동작 가능한 유연성이 매력적인 것이 눈에 많이 띄는 것 같다.   

<br>

---

<br>

# 🐝스마트디바이스 실습 13주차

### 실습 유의점
* Node-Red에서 구족에 필요한 설정 값 설정 포드번호 1883 일치.
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/3ed5e422-6621-459c-ab36-3315a930e8af)

## [실습] MQTT와 DHT11 온도 습도 내용 출력하기
```c++
#include <EspMQTTClient.h> // PubSubclient 라이브러리를 포함한 ESP32 MQTT Client 라이브러리
#include <DHT.h> //DHT11 라이브러리
#define DHTTYPE DHT11 // DHT 센서 타입 정의

DHT dht(13, DHTTYPE); //DHT 설정 dht( 핀, DHT 종류)

float temp1,humid1;
char temp[10]; // temp, humid 를 문자열로 합쳐서 전송하기 위한 변수 정의
char humid[10];

EspMQTTClient client(
" /// ", // 와이파이 SSID
"12345678a", // PW
"mqtt-dashboard.com", // hivemq MQTT Broker 서버 IP// 클라이언트 이름
" /// ",
1883 // hivemq MQTT 포트번호
);

void setup()
{
Serial.begin(115200);
dht.begin();
client.enableDebuggingMessages(); // 직렬 출력으로 보낸 디버깅 메시지 사용
client.enableLastWillMessage("smartDeviceTopic/temp", "I am going offline");
}
void onConnectionEstablished(){
}
void loop() {
client.loop();
temp1 = dht.readTemperature(); // 온도를 읽어서 tem에 저장
humid1 = dht.readHumidity(); // 습도를 읽어서 hum에 저장
sprintf(temp, "%.2f" ,dht.readTemperature());
sprintf(humid, "%.2f" ,dht.readHumidity());

Serial.print(F("Humidity : "));
Serial.println(humid1);
Serial.print(F("Temperature : "));
Serial.println(temp1);

client.publish("mytopic/temp_201810070", temp); // mqtt 메세지
client.publish("mytopic/humid_201810070", humid); // mqtt 메세지
delay(3000);
}
```

## [실습 결과]
#### **시리얼 모니터 연결상태 확인**
![alpha](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/c17b8f75-c495-4d2a-8b6e-bf6afce43620)

#### **Node-Red 연결 확인과 디버그 노드 확인**
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/b0df391a-4603-4e9e-aa78-96fff6131729)

#### **Node-Red 대시보드로 온도 습도 최종 확인**
![b](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/ec7f8105-69ed-4f36-b1f1-28bdda7b0a1c)

* **문제 직면과 해결 과정**
1. Node-Red MQTT 브로커 노드와 아두이노가 연결이 되지 않아 DHT11의 온도&습도 대시보드가 출력 되지 않음.   
**해결 과정**   
  - 아두이노 쪽과 hivemq 설정을 먼저 확인하여 아두이노 코드와 esp32문제가 아닌것을 먼저 확인했다.
  - Node-Red에서 문제가있다 확신해 여러 작업 중 버전에따라 차이가 있을 수 있다는 점을 확인함 **[도움을 받은 사이트](https://community.hivemq.com/t/node-red-connecting-to-hive-mq/1603/3)**
  - 현재버전은 릴리즈 버전인 20.XX.XX 버전이었으므로 안전성이 높은 LTS 버전인 18.XX.XX으로 Node.js와 Node-Red를 재설치 하여 해결했다.

<br>

---

<br>

# 🐝스마트디바이스 실습 14주차

# ESP32의 AP 모드 
### AP 모드
1. 인터넷 연결 공유 : 인터넷에 연결된 ESP32를 사용하여 다른 디바이스가 인터넷에 접속할 수 있도록 공유 가능함
2. 로컬 네트워크 구성 : ESP32에 연결되어 데이터를 교환하거나 제어 가능함
3. 웹 서버 구축 : AP 모드로 설정하고 내장된 웹 서버를 활용하여 상호작용 가능한 웹 페이지를 호스팅 가능함

### Soft AP 모드
#### Soft AP 모드에서는 사용자가 원하는 SSID와 암호를 설정하여 ESP32를 사용자 정의 네트워크를 구성하고 관리하는 데 유용한 기능 Wi-Fi 네트워크의 액세스 포인트로 만들 수 있다.
1. 설정 및 구성 : ESP32에 연결하고 Wi-Fi 네트워크 설정을 구성 가능 함. 이를 통해 사용자는 웹 페이지 또는 CLI(Command Line Interface)를 통해 ESP32에 액세스하여 네트워크 설정, 보안 설정, IP 주소 할당 등을 변경 가능하다.
2. 로컬 서버 및 제어 :  웹 서버, MQTT 브로커, REST API 등의 서비스를 제공하고 다른 장치들이 ESP32에 연결되어 서비스에 접근하고 제어할 수 있다.
3. 임베디드 프로젝트 : 임베디드 프로젝트를 구성할 때 유용하다. 스마트 홈 장치, IoT 장치, 센서 네트워크 등에서 ESP32를 사용하여 로컬 네트워크를 구성하고 데이터를 수집하거나 제어 가능하다.

### Station Soft AP 모드 : ESP32가 동시에 Wi-Fi 스테이션과 소프트 액세스 포인트(AP)로 작동하는 모드
#### Soft AP 모드의 자주적 인터넷 접근을 허용하면서 내부와 외부 통신을 모두 받는 유연한 네트워크 모드
1. 외부 네트워크 연결 및 공유 : ESP32를 Station 모드로 설정하여 외부 Wi-Fi 네트워크에 연결할 수 있습니다. 동시에 Soft AP 모드로 설정하여 다른 장치들이 ESP32의 소프트 AP에 연결하고 인터넷에 접속할 수 있도록 공유할 수 있다. 이를 통해 ESP32는 외부 인터넷 연결을 공유하면서 로컬 네트워크를 제공할 수 있다.
2. 로컬 서버와 상호작용 : Station Soft AP 모드에서 ESP32는 외부 Wi-Fi 네트워크에 연결되어 서버와 통신하고, 동시에 소프트 AP를 통해 다른 장치들과 상호작용 할 수 있다. 이를 통해 ESP32는 로컬 서버와 통신하고 동시에 로컬 장치들과 데이터를 교환하거나 제어할 수 있다.

### 실습 유의점
* 실습동안의 포트 번호 80 유지 할 것

### [실습1] DHT11의 값을 웹 서버에 출력하기
```c++
#include <WiFi.h>
#include <DHT.h>
#define DHTTYPE DHT11
uint8_t DHTPin = 13; 
DHT dht(DHTPin, DHTTYPE); 
float Temperature;
float Humidity;
const char* ssid = " /// "; 
const char* password = " /// ";
WiFiServer server(80);
String header;
void setup() {
  Serial.begin(115200);
  pinMode(DHTPin, INPUT);
  dht.begin();
  Serial.print("Connecting to Wifi Network");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) 
  {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("Successfully connected to WiFi.");
  Serial.println("IP address of ESP32 is : ");
  Serial.println(WiFi.localIP());
  server.begin();
  Serial.println("Server started");
}
void loop(){
  Temperature = dht.readTemperature(); 
  Humidity = dht.readHumidity(); 
  WiFiClient client = server.available();
  if (client) 
  { 
    Serial.println("Web Client connected ");    
    String request = client.readStringUntil('\r');
    client.println("HTTP/1.1 200 OK");
    client.println("Content-type:text/html");
    client.println("Connection: close");
    client.println();
    client.println("<!DOCTYPE html><html>");
    client.println("<head><meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
    client.println("<link rel=\"icon\" href=\"data:,\">");
    client.println("</style></head><body><h1>ESP32 Web Server Reading sensor values</h1>");
    client.println("<h2>DHT11</h2>");
    client.println("<h2>Microcontrollerslab.com</h2>");
    client.println("<table><tr><th>MEASUREMENT</th><th>VALUE</th></tr>");
    client.println("<tr><td>Temp. Celsius</td><td><span class=\"sensor\">");
    client.println(dht.readTemperature());
    client.println(" *C</span></td></tr>"); 
    client.println("<tr><td>Temp. Fahrenheit</td><td><span class=\"sensor\">");
    client.println(1.8 * dht.readTemperature() + 32);
    client.println(" *F</span></td></tr>"); 
    client.println("<tr><td>Humidity</td><td><span class=\"sensor\">");
    client.println(dht.readHumidity());
    client.println(" %</span></td></tr>"); 
    client.println("</body></html>"); 
    client.stop();
    client.println();
    Serial.println("Client disconnected.");
    Serial.println("");
  }
}
```

# [실습1 결과]
* 시리얼 모니터로 생성된 서버 ip값과 연결 확인    
![실습1 시리얼모니터](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/43b438a0-b0ae-4c16-8895-9f01c8f729da)

* 출력 화면    
![실습1결과](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/520e225a-bdec-4905-9b26-a8c93a944755)

### [실습2] 웹서버를 꾸미고 실습과정1을 출력
```c++
#include "WiFi.h"
#include "ESPAsyncWebSrv.h"
#include <DHT.h>
const char* ssid = " /// ";
const char* password = " /// ";
#define DHTPIN 13 
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);
AsyncWebServer server(80);
String readDHTTemperature() {
  float t = dht.readTemperature();
  if (isnan(t)) {    
    Serial.println("Failed to read from DHT sensor!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}
String readDHTHumidity() {
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("Failed to read from DHT sensor!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML><html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" integrity="sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" crossorigin="anonymous">
  <style> // css 적용 전 기본 값 초기화
    html {
     font-family: Arial;
     display: inline-block;
     margin: 0px auto;
     text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels{
      font-size: 1.5rem;
      vertical-align:middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body style="background-color:#FFE4C4;"> // 주 페이지 작성
  <h2 style="background-color:#FF8C00;color:#FFFFFF";">Add Details For ESP32 DHT Server</h2>
  <p style="background-color:	#FFFACD;>
    <span class="dht-labels"><i class="fa fa-thermometer-three-quarters" aria-hidden="true" style="color:#DC143C"></i> Temp : </span> 
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="font">&#186;C</sup>
  </p>
  <p style="background-color:	#FFFACD;>
    <span class="dht-labels"><i class="fa fa-bath" aria-hidden="true" style="color:#1E90FF"></i> Humid : </span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="font">&percnt;</sup>
  </p>
</body>
<script> // DHT 서버통신으로 온도, 습도 가져오기 위한 스크립트 작성
setInterval(function ( ) {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 10000 ) ;
setInterval(function ( ) {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 10000 ) ;
</script>
</html>)rawliteral";
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
  return String();
}
void setup(){ // 서버 구동 코드
  Serial.begin(115200);
  dht.begin();
  
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi..");
  }
  Serial.println(WiFi.localIP());
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });
  server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/plain", readDHTTemperature().c_str());
  });
  server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/plain", readDHTHumidity().c_str());
  });
  server.begin();
}

void loop(){ }
```

# [실습2 결과]
![실습2결과](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/a750959d-42dd-455c-8b79-fbe03fc9167f)

### [실습3] 클라이언트 서버에서 버튼 제어를 통한 LED ON/OFF
```c++
#include <WiFi.h>
#define gpio23LEDPin 23 
#define gpio22LEDPin 22 
const char* ssid = "Hello"; 
const char* password = "05190519";
int gpio23Value; 
int gpio22Value;
WiFiServer espServer(80);
String request;
void setup() 
{
  Serial.begin(115200);
  
  pinMode(gpio23LEDPin, OUTPUT);
  pinMode(gpio22LEDPin, OUTPUT);
 
  digitalWrite(gpio23LEDPin, LOW);
  digitalWrite(gpio22LEDPin, LOW);
  
  Serial.print("\n");
  Serial.print("Connecting to: ");
  Serial.println(ssid);
  WiFi.mode(WIFI_STA); 
  WiFi.begin(ssid, password); 
  while(WiFi.status() != WL_CONNECTED)
  {
    Serial.print("*");
    delay(100);
  }
  Serial.print("Connected to Wi-Fi: "); Serial.println(WiFi.SSID()); // Serial.print("\n");
  delay(3000);

  Serial.println("Starting ESP32 Web Server");
  espServer.begin(); 
  Serial.println("ESP32 Web Server Started"); // Serial.print("\n");

  Serial.print("The URL of ESP32 Web Server is: ");
  Serial.print("http://"); Serial.println(WiFi.localIP()); // Serial.print("\n");

  Serial.println("Use the above URL in your Browser to access ESP32 Web Server\n");
}
void loop()
{
  WiFiClient client = espServer.available(); 
  if(!client)
  {
    Serial.println("Find Connectting");
    return;
  }
  Serial.println("New Client!!!");
  boolean currentLineIsBlank = true;
  while (client.connected())
  {
    if (client.available())
    {
      char c = client.read();
      request += c;
      Serial.write(c);
      if (c == '\n' && currentLineIsBlank)
      {
        if (request.indexOf("/GPIO23ON") != -1) 
        {
          Serial.println("GPIO23 LED is ON");
          digitalWrite(gpio23LEDPin, HIGH);
          gpio23Value = HIGH;
        } 
        if (request.indexOf("/GPIO23OFF") != -1)
        {
          Serial.println("GPIO23 LED is OFF");
          digitalWrite(gpio23LEDPin, LOW);
          gpio23Value = LOW;
        }
        if (request.indexOf("/GPIO22ON") != -1) 
        {
          Serial.println("GPIO22 LED is ON");
          digitalWrite(gpio22LEDPin, HIGH);
          gpio22Value = HIGH;
        } 
        if (request.indexOf("/GPIO22OFF") != -1)
        {
          Serial.println("GPIO22 LED is OFF");
          digitalWrite(gpio22LEDPin, LOW);
          gpio22Value = LOW;
        }
      
        client.println("HTTP/1.1 200 OK");
        client.println("Content-Type: text/html");
        client.println("Connection: close");
        client.println(); 
        client.println("<!DOCTYPE HTML>");
        client.println("<html>");
        
        client.println("<head>");
        client.println("<meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
        client.println("<link rel=\"icon\" href=\"data:,\">");
        
        client.println("<style>");
        
        client.println("html { font-family: Courier New; display: inline-block; margin: 0px auto; text-align: center;}");
        client.println(".button {border: none; color: white; padding: 10px 20px; text-align: center;");
        client.println("text-decoration: none; font-size: 25px; margin: 2px; cursor: pointer;}");
        client.println(".button1 {background-color: #FF0000;}");
        client.println(".button2 {background-color: #00FF00;}");
        client.println("</style>");
        client.println("</head>");
        client.println("<body>");
        client.println("<h2>Switch LED ESP32 Web Server</h2>");
        
        if(gpio23Value == LOW) 
        {
          client.println("<p>GPIO23 LED Status: OFF</p>");
          client.print("<p><a href=\"/GPIO23ON\"><button class=\"button button1\">Click to turn ON</button></a></p>");  
        } 
        else 
        {
          client.println("<p>GPIO23 LED Status: ON</p>");
          client.print("<p><a href=\"/GPIO23OFF\"><button class=\"button button2\">Click to turn OFF</button></a></p>"); 
        }
        
        if(gpio22Value == LOW) 
        {
          client.println("<p>GPIO22 LED Status: OFF</p>");
          client.print("<p><a href=\"/GPIO22ON\"><button class=\"button button1\">Click to turn ON</button></a></p>");  
        } 
        else 
        {
          client.println("<p>GPIO22 LED Status: ON</p>");
          client.print("<p><a href=\"/GPIO22OFF\"><button class=\"button button2\">Click to turn OFF</button></a></p>");  
        }
        
        client.println("</body>");
        client.println("</html>");
        
        break;  
      }
      if(c == '\n')
      {
        currentLineIsBlank = true;
      }
      else if(c != '\r')
      {
       currentLineIsBlank = false;
      }
    }
  }
 
  delay(1);
  request = "";
  //client.flush();
  client.stop();
  Serial.println("Client disconnected");
  Serial.print("\n");
}
```
* **[실습3 결과 영상 보러가기](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/868c00ef-659f-4669-a92a-ea2e55a78cea)**

* **문제 직면과 해결 과정**
1. 실습2, 실습3 에서 html,css,javascript 코드를 지원하는 라이브러리를 찾아 적용하고 스크립트 코드 작성에서 막혀 접근하기 어려웠다.    
**해결 과정**   
  - 이전 지인을 통해 라이브러리 종류를 추천 받아 http 통신관련 오픈소스 예제 있는 것을 사용하여 내 코드에 맞게 적용하여 사용하는 법을 적용했다.
  - 또한 내가 사용하고 있는 ipv4 네트워크가 아님 아두이노 실행후 시리얼 모니터에 출력 되는 서버 네트워크를 사용해야 된다는 점도 알게 되었다.
2. 실습3에서 역시 클라이언트인 나와 서버간 통신 문제를 해결하지 못해 LED가 점등되지 않음.    
**해결 과정**       
  - 코드에서 예제 gpio에 관련된 문자열이 많아 내가 사용한 23, 22 핀 적용 시 제대로 확인 작성하여 1차원적인 타자 오류 문제부터 해결했다.
  - 이전처럼 라이브러리 적용에 있어 http 통신부분을 수정하여 마무리 했다.

<br>

---

<br>

# 🐝스마트디바이스 실습 14주차

## 클라우드 컴퓨팅 : 인터넷을 통해 사용자에게 필요한 컴퓨팅 리소스를 제공하는 기술

### 클라우드 컴퓨팅의 특징
1. 확장성 : 사용자가 원하는 대로 자원을 증가시키거나 감소시키며 효율적으로 관리 가능하다.
2. 고가용성 : 다중 데이터 센터 및 서버를 이용하여 애플리케이션 실행 가능하며 시스템 장애시 서버 중단을 최소화 가능하다.
3. 유연성 : 가상서버, 스토리지, 데이터베이스, 가상머신 등 가진 서비스를 활용하여 유현하게 조합 가능하다.
4. 비용절감 : 크게는 필요한 서버, 작게는 특정 리소스를 구매할 필요가 없기에 비용 절감에 도움이 된다.

### 클라우드 컴퓨팅의 서비스 모텔
1. 인프라스트럭처 as a Service(IaaS): 가상 서버, 스토리지, 네트워크 등의 인프라를 제공, 사용자는 이 인프라에 대한 관리 책임을 가진다.
2. 플랫폼 as a Service(PaaS): 애플리케이션을 개발, 실행 및 관리하기 위한 플랫폼을 제공, 사용자는 애플리케이션 개발에 집중할 수 있다.
3. 소프트웨어 as a Service(SaaS): 애플리케이션 소프트웨어를 제공, 사용자는 애플리케이션에 대한 관리 책임을 가지지 않고, 기능을 사용할 수 있다.

### 클라우드 컴퓨팅의 배포 모텔
1. 퍼블릭 클라우드: 다수의 사용자가 공유하는 클라우드 환경입니다. 대표적인 예로는 AWS, Microsoft Azure, Google Cloud Platform 등이 있습니다.
2. 프라이빗 클라우드: 단일 기업이나 조직이 소유하고 운영하는 클라우드 환경이다. 보안과 컨트롤이 더 중요한 기업에서 사용될 수 있다.
3. 하이브리드 클라우드: 퍼블릭 클라우드와 프라이빗 클라우드를 조합하여 사용하는 환경이다. 기업은 중요한 데이터를 프라이빗 클라우드에 보관하면서 다른 리소스를 퍼블릭 클라우드에서 이용할 수 있다.

# 클라우드 컴퓨팅을 통한 (아마존 웹 서비스) AWS의 제공 기능
1. 컴퓨팅 서비스 : EC2(Elastic Compute Cloud)를 비롯하여 가상 서버 인스턴스를 제공하고, Lambda를 통해 서버리스 컴퓨팅 지원.
2. 스토리지 및 데이터베이스 서비스: S3(Simple Storage Service)는 객체 스토리지를 제공하고, RDS(Relational Database Service)는 관계형 데이터베이스를 호스팅한다.
3. 네트워킹 서비스: VPC(Virtual Private Cloud)를 통해 가상 네트워크를 설정하고, ELB(Elastic Load Balancer)를 통해 트래픽을 분산시킨다.
4. 인공지능 및 기계 학습: Amazon Rekognition, Amazon Polly, Amazon SageMaker 등과 같은 인공지능 및 기계 학습 서비스를 제공.
5. 보안 및 암호화: IAM(Identity and Access Management)을 통한 접근 제어, AWS KMS(Key Management Service)를 통한 암호화 등 보안 서비스를 제공.
6. 애플리케이션 통합: Amazon SQS(Simple Queue Service)를 통해 메시지 대기열을 구축하고, Amazon SNS(Simple Notification Service)를 통해 이벤트 기반 알림을 제공합니다.

## 학생에게 있어 AWS사용의 이점
1. 비싸고 사용하기 힘든 서버와 데이터배이스 구축에있어 시간과 비용을 절감시키는 효과를 볼 수 있다.
2. 정책과 비용표를 잘 준수했다는 예시로 적은돈 혹은 무료로 서버환경을 테스트해보고 자동화된 리소스를 활용해 보다 쉽게 구축 가능하다.
3. 보다 AWS 이점이 현재진행형으로 늘어남에 따라 AWS에서도 가이드라인, 실습자료들을 제공하여 보다 접근성이 낮아지고 있어 자료 조사도 용이하다.

* AWS 제공되는 강의 예시    
![image](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/96b52c19-e054-44fb-a757-3a29617603a6)

### 무엇보다 웹을 이용한 개발에서 23년 6월기준 요즘 트랜드에서 기업, 학교 불문하고 AWS가 빠지지 않는 이유도 위같이 접근성이 어려운 서버와 백엔드 관련 요소를 쉽게 사용하고 접할 수 있다는 점이다.

<br>

---

<br>

# 🐝스마트디바이스 실습 15주차

## Web환경
* 두 환경은 애플리케이션을 실행하고 제공하는 방식에서 차이가 있다.
* 웹 환경은 웹 브라우저를 통해 애플리케이션을 실행하는 방식을 의미하며, 사용자는 웹 브라우저를 통해 웹 애플리케이션에 접속하여 서비스를 이용한다.
* 웹 환경에서 애플리케이션은 웹 서버에서 호스팅되고, 사용자는 인터넷을 통해 해당 웹 서버에 접속하여 애플리케이션을 실행한다.
* HTML, CSS, JavaScript 등의 웹 기술을 사용하여 구축된다.
* 크로스 플랫폼 호환성이 높고 개발 비용이 비교적 낮아지는 장점이 있다.
## App환경
* 앱 환경은 모바일 기기나 데스크톱 환경에서 실행되는 애플리케이션을 의미하며, 앱 환경에서는 애플리케이션을 특정 플랫폼(예: Android, iOS, Windows)에 맞게 개발하여 설치하여 사용한다.
* 사용자는 해당 플랫폼의 앱 스토어를 통해 애플리케이션을 다운로드하고 설치한 후 실행하며 앱 환경은 모바일 기기의 특성에 맞게 최적화되어 있다.
* 앱 환경은 기기 기능을 최대한 활용할 수 있는 특성과 오프라인 기능을 제공하는 장점이 있다.

## AWS에서의 MQTT NODE-RED
1. MQTT : AWS IoT 서비스는 MQTT 프로토콜을 기반으로한 메시징 서비스를 제공한다.
  - MQTT는 경량의 발행-구독(Publish-Subscribe) 메시징 프로토콜로, 저전력 장치나 제한된 네트워크 대역폭을 가진 장치들과 효율적으로 통신하기 위해 설계되어 있다.
  - AWS IoT에서는 MQTT를 통해 디바이스와 클라우드 간의 메시지 교환을 가능하게 하며, 메시지를 구독하고 발행하는 기능을 제공한다.
2. Node-RED: 이번 실습에서 중요한 점은 Node-RED는 이곳에서 서버 구동과 동시에 client의 창으로써 여러 정보를 사용자에게 제공한다는 것이다.
  - AWS에서 Node-RED를 사용하면 MQTT를 통해 수신한 메시지를 가공하고, 클라우드의 다른 서비스와 통합하여 자동화된 작업을 수행할 수 있다.

## 디바이스의 String 전처리 방식
* 전처리는 데이터의 정제, 변환, 필터링 등을 수행하여 데이터를 분석하거나 다른 시스템과 통합하기 위해 수행한다.
* 문자열 자르기, 공백 제거, 문자열 변환, 데이터 필터링, 데이터 형식 변환, 데이터 유효성 검사 등을 시행할 수 있다.

## [번외 AWS 연동 실습]

### 실습 참고 사이트
* [ts 15주차 정리내용](https://yejin0509.github.io//2023-06-07-week15/)
* [전체적인 AWS를 통한 운영과 인증방법](https://velog.io/@cheesam31/ESP32-with-AWS-IoT-2-)

### 실습 유의점
* AWS 인증서 잘 유지하기 뒤에 보안인증용 헤더에서 사용해야 할게 많다.
![AWS인증키](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/af3edbd5-02ce-4320-9003-3545375fe061)

### [실습1] AWS와 아두이노 연결 

### secret 헤더 생성
```c++
#include <pgmspace.h>

#define SECRET
#define THINGNAME "ESP32"

const char WIFI_SSID[] = "Hello";
const char WIFI_PASSWORD[] = "05190519";
const char AWS_IOT_ENDPOINT[] = "엔드포인트 주소 가져오기";  //amazon endpoint

// Amazon Root CA 1
static const char AWS_CERT_CA[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
// CA 문서 긁어올 것
-----END CERTIFICATE-----
)EOF";

// Device Certificate
static const char AWS_CERT_CRT[] PROGMEM = R"KEY(
-----BEGIN CERTIFICATE-----
// 디바이스 인증서
-----END CERTIFICATE-----
)KEY";

// Device Private Key
static const char AWS_CERT_PRIVATE[] PROGMEM = R"KEY(
-----BEGIN RSA PRIVATE KEY-----
// private 개인 인증서
-----END RSA PRIVATE KEY-----
)KEY";
```

### 통신을 위한 코드 구성
```c++
#include "secret.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include "WiFi.h"

// The MQTT topics that this device should publish/subscribe
#define AWS_IOT_PUBLISH_TOPIC   "smartDevice/pub"
#define AWS_IOT_SUBSCRIBE_TOPIC "smartDevice/sub"

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);

void connectAWS()
{
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.println("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
    Serial.print(".");
  }

  // Configure WiFiClientSecure to use the AWS IoT device credentials
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  // Connect to the MQTT broker on the AWS endpoint we defined earlier
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);

  Serial.print("Connecting to AWS IOT");

  while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
  }

  if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  // Subscribe to a topic
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);

  Serial.println("AWS IoT Connected!");
}

void publishMessage()
{
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["sensor_a0"] = analogRead(0);
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // print to client

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);

//  StaticJsonDocument<200> doc;
//  deserializeJson(doc, payload);
//  const char* message = doc["message"];
}

void setup() {
  Serial.begin(9600);
  connectAWS();
}

void loop() {
  publishMessage();
  client.loop();
  delay(1000);
}
```

# [실습1 결과]
![통신연결](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/69a72540-b46f-4be3-bb31-0edbd9f8a9fa)

### [실습2] AWS와 아두이노 DHT11연결 
```c++
#include "secret.h"
#include <WiFiClientSecure.h>
#include <MQTTClient.h>
#include <ArduinoJson.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>
#include <WiFi.h>

// AWS IoT 설정
#define AWS_IOT_PUBLISH_TOPIC   "smartDevice/pub"
#define AWS_IOT_SUBSCRIBE_TOPIC "smartDevice/sub"

// DHT11 센서 설정
#define DHT_PIN 23       // DHT11 데이터 핀
#define DHT_TYPE DHT11  // DHT11 센서

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client = MQTTClient(256);

DHT dht(DHT_PIN, DHT_TYPE);

void connectAWS()
{
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.println("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
    Serial.print(".");
  }

  // Configure WiFiClientSecure to use the AWS IoT device credentials
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);

  // Connect to the MQTT broker on the AWS endpoint we defined earlier
  client.begin(AWS_IOT_ENDPOINT, 8883, net);

  // Create a message handler
  client.onMessage(messageHandler);

  Serial.print("Connecting to AWS IoT");

  while (!client.connect(THINGNAME)) {
    Serial.print(".");
    delay(100);
  }

  if(!client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  // Subscribe to a topic
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);

  Serial.println("AWS IoT Connected!");
}

void publishMessage(float temperature, float humidity)
{
  StaticJsonDocument<200> doc;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);

  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
  Serial.println("incoming: " + topic + " - " + payload);
}

void setup() {
  Serial.begin(9600);
  connectAWS();
  dht.begin();
}

void loop() {
  // 온습도 데이터 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();
  Serial.println(temperature);
  Serial.println(humidity);
  // 유효한 값인지 확인
  // if (isnan(temperature) || isnan(humidity)) {
  //   Serial.println("Failed to read from DHT sensor!");
  //   return;
  // }

  // 온습도 데이터를 AWS IoT에 전송
  publishMessage(temperature, humidity);

  // AWS IoT 클라이언트 루프
  client.loop();

  delay(1000);
}
```
# [실습2 결과]
![온도통신](https://github.com/SoexDobin/SmartDeviceWiki/assets/56966606/2e150ace-d241-4e5a-b9c3-1596fc239c7d)

* **문제 직면과 해결 과정**
1. secret 헤더 작성 과정에서 인증서 문제로 연결이 불가했다.   
**해결 과정**        
  - 본 과목 ts 예진씨의 깃허브에서 실습 과정 중 인증서에 대한 언급을 했었는데 secret헤더의 쓰임새를 이해 하지 않고 진행한 것이 문제가 되었다.
  - CA 인증서를 따로 가져와야하며 나머지는 실습 유의사항에서 언급했듯 잘 다운로드 했으면 메모장등의 텍스트 파일을 통해 접근하여 사용가능하다.

<br>

---

<br>
