# 한화생명 전국 영업점 대시보드 🏢

전국 500개 영업점의 판매 실적을 시각화하고 AI 챗봇으로 분석하는 대시보드입니다.

## 🎯 주요 기능

### 📊 데이터 시각화
- **한국 지도**: Leaflet을 이용한 지점별 분포도
  - 원의 크기 = 설계사수
  - 원의 색상 = 최근 3개월 평균 APE (빨강→초록)
  - 클릭 시 지점 상세정보 표시

- **본부별 순위**: Chart.js 바 차트로 15개 본부의 평균 APE 비교

- **성장률 TOP 10**: 전년 동월 대비 성장률 상위 10개 지점 목록

- **상품군 비중**: 종신, 건강, 연금, 변액 판매 비중 파이 차트

### 🤖 AI 챗봇
- Claude Sonnet 4.6 모델 기반
- 전체 Excel 데이터를 분석한 상세 인사이트 제공
- 대화 히스토리 유지
- 스트리밍 응답으로 자연스러운 사용자 경험

## 🛠 기술 스택

### 프론트엔드
- **HTML/CSS/JavaScript**: Vanilla JS로 구현
- **지도**: Leaflet 1.9.4
- **차트**: Chart.js 3.9.1
- **데이터 처리**: SheetJS (XLSX 읽기)

### 백엔드
- **프록시 서버**: Node.js (API 키 보안)
- **API**: Claude API (Anthropic)
- **환경 설정**: dotenv

## 📋 사전 요구사항

- Node.js 14+
- Python 3.x
- Anthropic API 키 (https://console.anthropic.com)

## 🚀 설치 및 실행

### 1. 저장소 클론
```bash
git clone https://github.com/leehansaem-maker/hanwha-dashboard.git
cd hanwha-dashboard
```

### 2. 환경 설정
```bash
cp .env.example .env
```

`.env` 파일을 열어 Claude API 키를 입력합니다:
```
CLAUDE_API_KEY=your_api_key_here
```

### 3. 의존성 설치
```bash
npm install
```

### 4. 서버 실행 (2개 터미널)

**터미널 1 - API 프록시 서버**
```bash
npm start
# 또는
node api-proxy.js
```

**터미널 2 - HTTP 서버**
```bash
npm run server
# 또는
python3 -m http.server 8000
```

### 5. 브라우저에서 접속
```
http://localhost:8000/index.html
```

## 📁 파일 구조

```
hanwha-dashboard/
├── index.html           # 메인 대시보드 (HTML + CSS + JS)
├── api-proxy.js         # Claude API 프록시 서버
├── hanwha-branches.xlsx # 데이터 (4개 시트)
├── package.json         # Node.js 의존성
├── .env.example         # 환경 변수 템플릿
└── .gitignore          # Git 무시 파일
```

## 📊 데이터 구조 (Excel)

### 지점마스터 (500행 × 11열)
- 지점코드, 지점명, 소속본부, 시도, 시군구
- 위도, 경도, 개소년도, 지점유형, 설계사수, 핵심상품군

### 월별실적 (12,000행 × 14열)
- 년월, 지점코드, 신계약건수, APE_백만원, 해약건수, 해약률
- 유지율(13회차, 25회차), 신규/기존고객수
- 상품군 비중(종신, 건강, 연금, 변액)

### 본부코드 (15행 × 4열)
- 본부코드, 본부명, 관할시도, 소속지점수

### 컬럼설명 (29행 × 4열)
- 메타데이터 (모든 컬럼의 설명)

## 🔐 보안 주의사항

- Claude API 키는 절대 코드에 포함하지 마세요
- `.env` 파일은 `.gitignore`에 포함됨 (버전 관리 제외)
- 배포 시 서버 환경 변수로 설정하세요

## 💡 AI 챗봇 활용 예시

```
사용자: "경기강남본부의 상세 정보를 알려줘"
챗봇: [전체 데이터 기반으로 본부 통계, 산하 지점, 성과 등 상세 분석]

사용자: "상위/하위 지점은 어디야?"
챗봇: [APE 기준 순위, 성장률, 설계사수 등 비교 분석]

사용자: "종신 상품의 판매 비중이 어떻게 돼?"
챗봇: [전국 평균, 본부별, 지점별 상품군 분석]
```

## 📈 주요 인사이트

- 상위 5개 지점: 안산2, 유성3, 은평4, 의왕, 강동2
- 최고 본부: 경기강남본부 (평균 APE 272.2백만원)
- 전국 평균 APE: 185.8백만원
- 평균 유지율: 81.0%

## 🔗 관련 자료

- [Leaflet 문서](https://leafletjs.com)
- [Chart.js 문서](https://www.chartjs.org)
- [Claude API 문서](https://docs.anthropic.com)
- [SheetJS 문서](https://sheetjs.com)

## 📄 라이선스

MIT License

## 👨‍💻 개발자

한화생명 대시보드 프로젝트
- 대시보드: HTML + JavaScript (Vanilla)
- API: Node.js + Claude AI
