# 전기차 충전 예약 서버와 운영 대시보드

FastAPI와 SQLAlchemy로 예약 데이터를 관리하고, 사용자와 운영자가 서로 다른 React 화면에서 같은 세션을 조회합니다. 중복 예약 방지와 차량 입차 시점의 예약 대조가 핵심입니다.

| 변경하려는 동작 | 먼저 볼 파일 |
| --- | --- |
| 예약 생성과 중복 확인 | [CRUD 로직](backend/app/crud.py) |
| 충전 세션과 차량 데이터 | [데이터 모델](backend/app/models.py) |
| 운영자 요청 처리 | [관리자 라우터](backend/app/routers/admin.py) |
| 현지 시각과 UTC 변환 | [시간 처리](backend/app/time_utils.py) |

사용자 시연 순서는 [예약 데모](https://github.com/skku970412/final_proj_ee_demo)에서도 확인할 수 있습니다.

## 예약 화면 실행

Python, Node.js와 npm을 준비합니다. 아래 명령은 저장소 루트에서 실행합니다. 로컬 데모에서는 별도의 SQLite 파일을 사용하고 관리자 계정 정보는 [서버 설정](backend/app/config.py)에 맞춰 환경 변수로 지정하세요.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows PowerShell에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 두 Vite 서버의 실제 주소는 터미널에 표시됩니다. 포트가 바뀌면 `CORS_ORIGINS`와 `VITE_API_BASE`를 확인하세요.

| 확인 지점 | 기대하는 동작 |
| --- | --- |
| `http://localhost:8000/health` | FastAPI 서버가 `ok` 상태를 반환합니다. |
| [사용자 화면](user-front/) | 빈 시간대를 선택해 예약하고 내역을 조회합니다. |
| [관리자 화면](admin-front/) | 같은 세션과 시간대에 해당 예약이 표시됩니다. |
| [예약 API](backend/app/routers/reservations.py) | 예약을 취소하면 사용 가능한 시간대에 다시 나타납니다. |

예약 데이터는 UTC로 처리하고 화면은 `BUSINESS_TIMEZONE`에 맞춰 표시합니다. 기본 시간대는 `Asia/Seoul`입니다.

## 번호판과 예약 대조

[인식 라우터](backend/app/routers/plates.py)는 `POST /api/license-plates`로 이미지를 받습니다. 인식한 번호와 촬영 시각을 `POST /api/plates/match`에 전달하면 서버가 해당 시간대의 예약을 찾습니다.

[매칭 검증 기록](docs/plate-match-verification.md)에서 일치한 경우와 실패한 경우를 비교할 수 있습니다. 인식 문자열이 맞는데도 예약이 조회되지 않으면 촬영 시각, 시간대, 예약 시작·종료 시각부터 확인하세요.

## 외부 인식 서비스 연결

웹 예약을 확인한 후 번호판 인식을 추가합니다. `PLATE_SERVICE_URL`은 별도 인식 서버의 주소이며 기본값은 `http://localhost:8001/v1/recognize`입니다. [서비스 규격](docs/plate-service.md)과 [카메라 실행 방법](camera-capture/README.md)을 참고하세요.

카메라 없이 연동을 확인하려면 인식 서버를 먼저 실행하고 테스트 이미지를 예약 서버에 전송합니다.

```sh
curl -F "image=@example.jpg" http://localhost:8000/api/license-plates
```

이미지 업로드는 테스트용으로 제공된 파일이나 전송 권한이 있는 이미지로 진행하세요.
