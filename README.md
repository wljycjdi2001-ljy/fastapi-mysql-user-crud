# FastAPI + MySQL 회원 관리

SQLAlchemy 없이 **PyMySQL**로 SQL을 직접 작성해 만든 회원 관리 서비스입니다.
같은 기능을 **v1(한 파일)** 로 먼저 만들고, **v2(역할별 폴더 구조)** 로 리팩터링했습니다.

## 기능

| 기능 | JSON API | HTML 화면 |
| --- | --- | --- |
| 회원가입 | `POST /api/users` | `GET·POST /signup` |
| 목록 조회 | `GET /api/users` | `GET /` |
| 상세 조회 | `GET /api/users/{id}` | `GET /users/{id}` |
| 비밀번호 수정 | `PUT /api/users/{id}/password` | `POST /users/{id}/password` |
| 회원 탈퇴 | `DELETE /api/users/{id}` | `POST /users/{id}/delete` |

- 휴대폰 번호는 `010-1234-5678` 형식만 허용하고(정규표현식), 중복 가입은 `409`로 막습니다.
- 비밀번호는 **bcrypt 해시**로 저장하고, 수정·탈퇴할 때 현재 비밀번호로 본인 확인을 합니다.
- 응답 모델(`UserOut`)에 비밀번호를 넣지 않아 해시가 밖으로 나가지 않습니다.
- 모든 SQL은 `%s` 자리표시자를 사용합니다(SQL 인젝션 방지).
- HTML 폼은 처리 후 `303` 리다이렉트(PRG 패턴)로 새로고침해도 중복 전송되지 않습니다.

## 기술 스택

Python · FastAPI · PyMySQL · MySQL 8 · Pydantic v2 · bcrypt · Jinja2

## 폴더 구조

```
.
├── v1/                     # 한 파일 버전
│   ├── main.py             # DB 연결, 모델, SQL, 업무 로직, API, 화면 전부
│   └── templates/
├── v2/                     # 역할별로 나눈 버전
│   ├── main.py             # 앱 생성 + 라우터 등록
│   ├── app/
│   │   ├── config.py       # DB 접속 정보 (환경변수)
│   │   ├── database.py     # 연결, get_db 의존성, 테이블 생성
│   │   ├── schemas.py      # Pydantic 모델
│   │   ├── security.py     # bcrypt 해시
│   │   ├── crud.py         # SQL 실행
│   │   ├── services.py     # 업무 규칙 (중복, 본인 확인)
│   │   └── routers/        # api_users.py(JSON API), pages.py(HTML 화면)
│   └── templates/
├── sql/schema.sql          # DB·테이블 생성 SQL
└── postman/                # Postman 테스트 컬렉션
```

### v1 → v2에서 바뀐 점

- **파일 분리**: 기능별 모듈로 나누고 `import`로 사용
- **`Depends(get_db)`**: 요청마다 FastAPI가 DB 연결을 넣어 주고, 응답이 끝나면 닫음
- **`APIRouter`**: API와 화면 라우터를 나누고 `main.py`에서 `include_router`로 합침
- 설정값을 환경변수(`os.getenv`)로 분리

## 실행 방법

1. MySQL 8 서버를 실행합니다. DB와 `user` 테이블은 서버가 시작될 때 자동으로 만들어집니다(`sql/schema.sql`과 같은 내용).
2. 패키지를 설치합니다.
   ```bash
   cd v2            # 또는 v1
   pip install -r requirements.txt
   ```
3. DB 비밀번호를 환경변수로 설정합니다.
   ```powershell
   # Windows PowerShell
   $env:DB_PASSWORD="본인_MySQL_비밀번호"
   ```
   ```bash
   # macOS / Linux
   export DB_PASSWORD="본인_MySQL_비밀번호"
   ```
   필요하면 `DB_HOST`(기본 127.0.0.1), `DB_PORT`(3306), `DB_USER`(root), `DB_NAME`(fastapi_db)도 바꿀 수 있습니다.
4. 서버를 실행합니다.
   ```bash
   uvicorn main:app --reload
   ```
5. 브라우저에서 http://127.0.0.1:8000 (화면), http://127.0.0.1:8000/docs (API 문서)를 엽니다.
   API는 `postman/` 폴더의 컬렉션을 Postman에 가져와서 테스트할 수 있습니다.
