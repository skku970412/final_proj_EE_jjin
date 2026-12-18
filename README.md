# 전기차 충전 예약 서버와 운영 대시보드

FastAPI와 SQLAlchemy로 예약 데이터를 관리하고, 사용자와 운영자가 서로 다른 React 화면에서 같은 세션을 조회합니다. 중복 예약 방지와 차량 입차 시점의 예약 대조가 핵심입니다.

## 1. 예약과 입차 판정의 차이

| 요청 | 질문 | 처리 결과 |
| --- | --- | --- |
| `POST /api/plates/verify` | 이 차량이 이 시간에 예약할 수 있는가? | 예약 가능 여부와 충돌 정보 |
| `POST /api/reservations` | 요청한 세션과 시간을 예약할 수 있는가? | 새 예약 또는 중복·입력 오류 |
| `POST /api/plates/match` | 촬영 시점에 실제로 유효한 예약이 있는가? | 일치 여부와 해당 예약 |
| `DELETE /api/reservations/{reservation_id}` | 이 예약을 취소할 수 있는가? | 취소 처리 결과 |

[라우터](backend/app/routers/reservations.py)는 요청을 받고 [스키마](backend/app/schemas.py)는 입력을 검증합니다. 겹치는 시간대와 차량 번호를 찾는 조건은 [CRUD 로직](backend/app/crud.py)에서 확인할 수 있습니다.

## 2. 시간 경계에서 생기는 차이

[예약 조회 코드](backend/app/crud.py)는 차량 번호가 같고 `시작 시각 ≤ 촬영 시각 < 종료 시각`인 예약을 찾습니다. 예를 들어 같은 날 14:00부터 14:30까지 테스트 차량 한 대만 예약했다면 다음과 같이 판정합니다.

| 요청 | 예상 응답 | 이유 |
| --- | --- | --- |
| 같은 차량, 14:00 | `match=true` | 시작 시각을 포함합니다. |
| 같은 차량, 14:30 | `match=false` | 예약이 끝나는 시각입니다. |
| 다른 차량, 14:15 | `match=false` | 시간은 맞지만 차량 번호가 다릅니다. |

HTTP 200은 요청이 처리됐다는 뜻입니다. 차량 승인 여부는 응답의 `match`에서 확인합니다. [매칭 검증 기록](docs/plate-match-verification.md)에는 일치, 시간 불일치, 번호 불일치 사례가 있습니다.

예약 시간이 어긋나면 [시간 변환](backend/app/time_utils.py)에서 UTC와 영업 시간대 간 변환을 확인합니다. 저장 형식은 [데이터 모델](backend/app/models.py), 관리자 작업은 [관리자 라우터](backend/app/routers/admin.py)를 참고하세요.

## 3. 로컬에서 입차 판정 재현하기

Python, Node.js, npm을 준비하고 저장소 루트에서 실행합니다. [설치 스크립트](setup.sh)가 Python 가상환경과 웹 의존성을 준비합니다. 데모 데이터는 별도 SQLite 파일에 저장합니다.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 접속 주소는 각 Vite 서버가 출력한 값을 사용하세요. 관리자 설정과 허용 주소는 [환경 설정](backend/app/config.py)에서 확인합니다.

| 구성 요소 | 확인 방법 |
| --- | --- |
| [FastAPI 서버](backend/app/main.py) | `http://localhost:8000/health`가 `ok`를 반환하는지 확인합니다. |
| [사용자 화면](user-front/) | 테스트 차량으로 빈 시간대를 예약합니다. |
| [관리자 화면](admin-front/) | 같은 세션, 차량, 시간대의 예약이 나타나는지 확인합니다. |

웹에서만 요청이 실패하면 `VITE_API_BASE`가 서버 주소를 가리키는지, 실제 Vite 포트가 `CORS_ORIGINS`에 들어 있는지 확인하세요.

아래 예시의 `plate`와 `timestamp`를 테스트 예약의 차량 번호와 시간으로 바꾸세요. 시각에 포함된 `+09:00`은 한국 시간임을 나타냅니다.

```sh
curl -H 'Content-Type: application/json' -d '{"plate":"12가3456","timestamp":"2026-06-01T14:15:00+09:00"}' http://localhost:8000/api/plates/match
```

별도의 [번호판 인식 라우터](backend/app/routers/plates.py)는 `PLATE_SERVICE_URL`로 이미지를 전달합니다. [서비스 규격](docs/plate-service.md)을 확인한 뒤 [카메라 워커](camera-capture/README.md)를 연결하세요. 사용자 화면에서의 시연은 [예약 데모](https://github.com/skku970412/final_proj_ee_demo)에 정리했습니다.
