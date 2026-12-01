# StockLog

Java로 구현한 주식 정보 조회·시각화 데스크톱 애플리케이션입니다.  
국내외 주가 데이터를 외부 API로 조회하고, Swing 기반 화면과 차트로 정보를 확인할 수 있도록 구현했습니다.

<img width="1179" height="1355" alt="image" src="https://github.com/user-attachments/assets/4dad872e-f2b1-4412-a9d6-48697a8b355c" />



## 주요 기능

- 종목 코드를 기반으로 국내 주가 데이터 조회
- 기준일, 종목명, 시장 구분, 종가, 시가, 고가 등 주가 정보 파싱
- Alpha Vantage API를 활용한 미국 주식 데이터 조회
- Swing 기반 주식 관리 화면 구성
- JFreeChart를 활용한 주가 데이터 시각화
- 로그인·회원가입, 종목 정보, 매수·매도 화면 관련 기능 구성

## Tech Stack

- **Language**: Java
- **UI**: Java Swing
- **Data Visualization**: JFreeChart
- **API / Data**: 공공데이터포털 주가 API, Alpha Vantage
- **Data Processing**: JSON, XML, Gson, Jackson
- **Web Parsing**: Jsoup
- **Build**: Gradle

## Project Structure

```
src/
├── Main.java                  # 국내 주가 API 조회 및 XML 파싱
├── USstockChart.java          # 미국 주식 API 조회
├── StockHome.java             # 주식 관리 화면
└── stocklogmanipulation/
    ├── Home.java              # 메인 화면
    ├── LoginSignin.java       # 로그인·회원가입
    ├── SellBuy.java           # 매수·매도 관련 화면 및 로직
    ├── StockInfo.java         # 종목 정보
    └── Panel*Action.java      # 화면별 기능 처리
```

## What I Learned

- Java에서 HTTP 요청을 보내 외부 금융 데이터를 수집하고 파싱하는 흐름
- XML·JSON 형태의 응답 데이터를 애플리케이션에서 사용할 수 있는 형태로 가공하는 방법
- Swing을 활용한 데스크톱 UI 구성과 이벤트 기반 화면 처리
- 주가 데이터를 사용자가 이해하기 쉽게 차트와 화면으로 표현하는 방법

## Note

이 저장소는 학습 및 프로젝트 결과물을 정리한 저장소입니다.  
외부 API 사용 시 개인 API Key 발급 및 설정이 필요합니다.
