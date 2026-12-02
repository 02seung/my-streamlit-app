# Thumbs Up AI · 구글 캘린더 일정 등록 (단독 실행판)

KT AIVLE School 미니프로젝트 3차 팀 앱(Thumbs Up AI)에서 **"2-4. 달력·일정 등록 (승우)"** 섹션만 떼어 단독으로 실행할 수 있게 만든 앱입니다.
`app.py`의 `[원본 섹션 시작]` ~ `[원본 섹션 끝]` 사이는 팀 최종본 코드를 수정 없이 옮긴 것입니다.

## 실행
```bash
pip install -r requirements.txt
streamlit run app.py                 # 인증정보가 없으면 자동으로 데모 모드
THUMBS_DEMO=1 streamlit run app.py   # 데모 모드 강제
```

## 실제 Google 캘린더로 실행 (실제 캡처용)
`.streamlit/secrets.toml` 파일을 만들고 아래 값을 넣습니다. **이 파일은 절대 GitHub에 올리지 마세요.**
```toml
OPENAI_API_KEY = "..."          # 자연어 일정 추출용
GOOGLE_CLIENT_ID = "..."
GOOGLE_CLIENT_SECRET = "..."
GOOGLE_REFRESH_TOKEN = "..."
GOOGLE_CALENDAR_ID = "primary"
```
값을 얻는 방법은 팀 노트북 `03 - AI 개인비서 기능 고도화 파일.ipynb`의 "6. Google 캘린더 인증" 절차와 같습니다.

## 데모 모드
Google·OpenAI 인증정보가 없으면 Google 캘린더 대신 앱 안의 임시 저장소를 씁니다.
중복 검사, 1시간 일정, 한국 시간 처리 등 저장 규칙은 원본 코드 그대로 동작합니다.
자연어 일정 추출(GPT)은 OpenAI 키가 있어야 동작합니다.
