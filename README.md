<p align="center">
  <img src="assets/banner.svg" alt="Laundry Manager" width="100%">
</p>

<p align="center">
  세탁이 낯선 20대를 위한, 쉽고 유용한 생활형 세탁 정보 추천 플랫폼입니다.<br>
  옷의 세탁 라벨을 찍으면 무엇을 조심해야 하는지, 어떻게 빨아야 하는지 알려 줘요.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Django-5.2-092E20?style=flat-square&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img src="https://img.shields.io/badge/CLOVA_OCR-03C75A?style=flat-square&logo=naver&logoColor=white">
  <img src="https://img.shields.io/badge/Roboflow-6706CE?style=flat-square&logo=roboflow&logoColor=white">
  <img src="https://img.shields.io/badge/Naver_Maps-03C75A?style=flat-square&logo=naver&logoColor=white">
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black">
</p>

---

## 🧺 무엇을 하나요

| | 기능 | 설명 |
|:-:|---|---|
| 📷 | **세탁 라벨 인식** | 케어 라벨 사진을 올리면 CLOVA OCR로 글자를 읽고, 세탁 기호 112종 정의와 맞춰 주의사항을 정리해요 |
| 🔍 | **세탁 기호 분류** | Roboflow 이미지 분류 모델로 라벨 속 세탁 기호를 알아봐요 |
| 🧴 | **얼룩 제거 가이드** | 커피·혈흔·립스틱 등 얼룩 47종을 단계별로 지우는 방법을 알려 줘요 |
| 📖 | **세탁 백과사전** | 세탁 용어, 소재별 세탁법, 건조·보관법 등 63개 항목을 모아 뒀어요 |
| 🗺️ | **주변 세탁소 지도** | 네이버 지도로 신촌·건대 근처 세탁소를 찾아 줘요 |
| 🗂️ | **세탁 기록 · 즐겨찾기** | 분석한 결과를 기록으로 남기고, 자주 보는 정보를 즐겨찾기해요 |
| 🔐 | **소셜 로그인** | Google · Kakao 계정으로 바로 시작해요 |

## 🔄 어떻게 동작하나요

```mermaid
flowchart LR
    U["📷 라벨 사진 업로드"] --> O["CLOVA OCR<br/>글자 인식"]
    U --> C["Roboflow<br/>세탁 기호 분류"]
    O --> R["룰 엔진<br/>services/text_rules.py"]
    C --> R
    R --> G["🧺 맞춤 세탁 가이드<br/>세탁 · 건조 · 주의사항"]
    G --> H["🗂️ 세탁 기록 저장"]
```

1. 사용자가 옷 안쪽의 세탁 라벨을 찍어 올립니다.
2. **CLOVA OCR**이 라벨의 글자(소재, 주의 문구)를 읽고, **Roboflow** 분류 모델이 세탁 기호를 알아봅니다.
3. 룰 엔진이 인식 결과를 세탁 기호 정의(`washing_symbol.json`)와 맞춰 세탁 방법, 건조 방법, 주의사항으로 정리합니다.
4. 로그인한 사용자는 결과를 세탁 기록으로 남겨 나중에 다시 볼 수 있습니다.

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
|---|---|
| **Backend** | Django 5.2 · Django REST framework · drf-yasg (Swagger / ReDoc) |
| **Frontend** | Django Template · Vanilla JavaScript · CSS |
| **Auth** | django-allauth (Google · Kakao 소셜 로그인) |
| **AI / 외부 API** | NAVER CLOVA OCR · Roboflow Classification · Naver Maps |
| **Database** | SQLite |
| **Data** | 세탁 기호 112종, 얼룩 47종, 백과사전 63항목, 세탁소 40곳 (`laundry_manager/json_data/`) |

## 🚀 시작하기

### 1. 설치

```bash
git clone https://github.com/pirogramming/Laundry-Manager.git
cd Laundry-Manager
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

> 패키지는 꼭 가상환경 안에서 설치해 주세요.

### 2. 환경 변수 (`.env`)

프로젝트 루트에 `.env` 파일을 만들고 아래 변수를 채웁니다. 값은 저장소에 올리지 않습니다.

| 변수 | 용도 |
|---|---|
| `APIGW_URL`, `SECRET_KEY_OCR` | NAVER CLOVA OCR 호출 주소와 시크릿 |
| `ROBOFLOW_API_KEY`, `RF_ENABLED`, `RF_CLASSIFY_MODEL`, `RF_CLASSIFY_VERSION`, `RF_CLASSIFY_THRESHOLD` | Roboflow 세탁 기호 분류 |
| `NAVER_MAP_CLIENT_KEY`, `NAVER_MAP_CLIENT_SECRET` | 네이버 지도 |
| `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET` | 네이버 검색 API |
| `GOOGLE_CLIENT_ID`, `GOOGLE_SECRET` | Google 로그인 |
| `KAKAO_CLIENT_ID`, `KAKAO_CLIENT_SECRET` | Kakao 로그인 |
| `WASHING_SYMBOL_PATH`, `OUTPUT_RESULTS_FOLDER` | 세탁 기호 정의 파일, OCR 결과 저장 경로 |

### 3. 실행

```bash
python manage.py migrate
python manage.py runserver
```

- 서비스: `http://localhost:8000/`
- API 문서: `http://localhost:8000/swagger/` · `http://localhost:8000/redoc/`

## 📁 폴더 구성

```
.
├── config/                      # Django 설정, 루트 URL, Swagger
├── laundry_manager/
│   ├── views/                   # 화면별 뷰 (ocr, classify, stains, dictionary, maps, history …)
│   ├── services/text_rules.py   # OCR 결과 → 세탁 가이드 룰 엔진
│   ├── functions/               # 정보·추천·결과 가공
│   ├── json_data/               # 세탁 기호, 얼룩, 백과사전, 세탁소 데이터
│   ├── templates/               # 페이지 템플릿
│   └── static/                  # 화면별 CSS·JS, 얼룩·백과사전 이미지
├── assets/                      # README 배너
└── requirements.txt
```

## 👥 팀

<p>
  <a href="https://github.com/ljo1010"><img src="https://github.com/ljo1010.png" width="64" height="64" alt="ljo1010" style="border-radius:50%"></a>
  <a href="https://github.com/galgalrobot"><img src="https://github.com/galgalrobot.png" width="64" height="64" alt="galgalrobot" style="border-radius:50%"></a>
  <a href="https://github.com/hdavidkim4326"><img src="https://github.com/hdavidkim4326.png" width="64" height="64" alt="hdavidkim4326" style="border-radius:50%"></a>
  <a href="https://github.com/yoyoori"><img src="https://github.com/yoyoori.png" width="64" height="64" alt="yoyoori" style="border-radius:50%"></a>
  <a href="https://github.com/jeun66"><img src="https://github.com/jeun66.png" width="64" height="64" alt="jeun66" style="border-radius:50%"></a>
</p>

<p align="center"><sub>🧺 Pirogramming 23rd · Seoul, South Korea</sub></p>
