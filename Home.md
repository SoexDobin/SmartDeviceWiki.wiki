# 스마트디바이스 실습 2주차

### [실습] 내부 LED 점등하기
```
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

# 스마트디바이스 실습 3주차

### 프로세서 종류와 특징

* MPU(Microprocessor Unit) : 마이크로프로세서를 가진 반도체 칩으로, 주로 단일 응용 프로그램을 실행하기 위한 범용 컴퓨팅 기기.

* MCU(Microcontroller Unit) : MPU와 비슷하지만 내장된 주변장치(디지털 입/출력, 타이머, ADC. 시리얼 통신 등)와 함께 작은 임베디드 시스템에 사용된다.

* Soc(System on a Chip) : 하나의 칩 안에 CPU, 주변장치, 메모리, 네트워크 인터페이스 등의 여러 하드웨어 시스템을 통합한 솔루션. 모바일 기기나 iot장치 등의 임베디드 시스템에서 사용된다.

* AP(Application Processor) : 모바일 기기나 테블릿 PC같은 멀티미디어 장치에서 사용되는 프로세서. 주로 다양한 응용 프로그램을 실행하기 위한 범용 컴퓨터 기기.

### ESP32 보드 핀맵 구성
![image](https://user-images.githubusercontent.com/56966606/225850157-7bba9518-b29e-4c9b-9795-b751dfe327bf.png)

### [실습] 외부 LED 점등하기
```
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


