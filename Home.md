# 스마트디바이스 실습 2주차

* **내부 LED 점등하기** 

```
int ledpin = 2; // 내부 핀 번호 담은 변수 생성 및 초기화

void setup() {
  pinMode(ledpin, OUTPUT); // --
}

void loop() {

  digitalWrite(ledpin, HIGH); // esp32에 전압 주기
  delay(1000);
  digitalWrite(ledpin, LOW); // esp32에 전압 주지 않기
  delay(2000);
}
```

* **실습 결과**   
https://user-images.githubusercontent.com/56966606/224246496-102febcd-20de-4207-82f1-182caf3006ee.mp4

* **문제 직면과 해결 과정**
1. ``` int ledpin = 2;```를 통해서 접근할 내부 LED핀의 핀번호를 가져오려해야 근본적으로 핀을 제어할 수 있다.

2. ```digitalWrite()``` 함수에서 인수 "HIGH"과 "LOW"는 전압을 주는 세기를 나타낸다. LOW로만 설정할 경우 연결이 되어있어도 절대로 점등되지 않는다.

# 스마트디바이스 실습 3주차



