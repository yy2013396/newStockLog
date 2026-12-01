# StockLog

Java로 만든 주식 매매 관리 데스크톱 애플리케이션입니다.

공공데이터포털과 Alpha Vantage API에서 국내외 주가 데이터를 받아오고,  
조회한 데이터를 Swing 화면과 차트로 확인할 수 있도록 구현했습니다.

<img width="1179" height="1355" alt="StockLog 실행 화면" src="https://github.com/user-attachments/assets/4dad872e-f2b1-4412-a9d6-48697a8b355c" />

## 구현 내용

주식 정보를 단순히 조회하는 데서 끝내지 않고, 한 화면에서 관심 종목과 보유 종목, 주가 정보, 매매 기록을 함께 확인할 수 있도록 구성했습니다.

- 종목 코드를 이용한 국내 주가 조회
- 기준일, 종목명, 시장 구분, 시가·종가·고가 등 데이터 파싱
- Alpha Vantage API를 이용한 미국 주식 데이터 조회
- 관심 종목 및 보유 종목 화면 구성
- 주식 매수·매도 기록 관리 화면 구현
- JFreeChart를 이용한 주가 데이터 시각화
- 로그인·회원가입 화면 구현
- 관련 뉴스 조회 화면 구성

## 사용 기술

**Java · Swing · JFreeChart · Gradle**

데이터 조회와 처리를 위해 공공데이터포털 API, Alpha Vantage,  
JSON/XML 파싱 라이브러리와 Jsoup을 사용했습니다.

## 코드 구성

- `Main.java`  
  국내 주가 API를 호출하고 XML 응답 데이터를 파싱합니다.

- `USstockChart.java`  
  Alpha Vantage API를 이용해 미국 주식 데이터를 조회합니다.

- `Home.java`  
  관심 종목, 보유 종목, 주가 차트, 매매 일지 등을 보여주는 메인 화면입니다.

- `LoginSignin.java`  
  로그인 및 회원가입 화면을 담당합니다.

- `SellBuy.java`  
  주식 매수·매도 기록과 관련된 화면 및 로직을 담당합니다.

- `StockInfo.java`  
  종목 정보를 조회하고 화면에 표시합니다.

## 구현하면서 다뤄본 것

외부 API 요청부터 응답 데이터 파싱, 화면 표시까지 하나의 흐름으로 직접 연결해봤습니다.  
또한 Swing의 이벤트 처리와 화면 구성, 주가 데이터를 차트와 테이블 형태로 표현하는 방법을 익혔습니다.

> 외부 API를 실행하려면 개인 API Key 설정이 필요합니다.
