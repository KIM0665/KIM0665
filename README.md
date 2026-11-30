# 김기윤 | 웹·앱 개발자

교육 서비스의 화면부터 API와 DB까지 개발하고 운영합니다.
Java·Spring 기반 서비스 개발을 중심으로, Python·FastAPI를 활용한 AI 연동과 환경 데이터 수집·검증을 경험했습니다.
환경공학 전공과 대기측정 현장 경험을 바탕으로, 업무의 맥락을 이해하고 운영 환경에서 결과를 확인합니다.

- 2024.07부터 교육 서비스 웹·앱 개발
- 2025.12부터 개발 단독 담당
- 포트폴리오: [kky.ai.kr](https://kky.ai.kr)

## 주요 경험

- **운영 쿼리 개선:** 실행 SQL과 소요 시간을 확인하고, 개발 MySQL·운영 MariaDB 환경에 맞게 인덱스와 쿼리를 수정해 특정 목록 조회 쿼리를 10초 이상에서 0.01초 이내로 단축
- **카카오 로그인 복구:** Cordova 플러그인 지원 종료에 대응해 Spring 서버의 REST API 토큰 교환 방식으로 7일 만에 복구
- **AI 서비스 연동:** Spring과 분리된 FastAPI AI 서버, 이미지 전처리 및 GPU 모델 서빙 구성
- **[손풀이 AI 채점](https://kky.ai.kr/case/auto-grading):** Gemma VLM 판정에서 시작해, 직접 라벨링한 풀이 83장으로 CoMER 기반 수식 OCR을 학습하고 프롬프트를 수정(판정 정확도 40~50% → 70%)한 뒤 Gemini로 전환해 개발 완료(출시 전)
- **[결측 데이터 추론](https://kky.ai.kr/case/data-inference):** 기준 모델·편향 항·행렬분해를 같은 조건에서 비교하고 단순한 모델을 기본안으로 선택(서비스 적용 전)

회사 업무의 상세 사례와 검증 범위는 [포트폴리오](https://kky.ai.kr)에서 확인할 수 있습니다.

## 개인 프로젝트

### ai_pipline — AI 개발 작업 파이프라인

Redmine에 할당한 일감을 AI CLI의 기획·구현·검증 단계로 연결하는 Python 기반 작업 자동화 도구입니다.
여러 모델의 역할과 실행 예산을 설정하고, 단계별 결과와 재작업 이력을 관리하도록 구성했습니다.

- **작업 흐름:** 요구사항 확인 → 기획 → 구현 → 검증, 검증 실패 시 재작업 및 상위 모델로 전환
- **실행 관리:** SQLite 트랜잭션으로 작업 상태·이벤트·토큰 사용량 기록, 중복 실행 방지와 중단 작업 복구
- **예산 관리:** 단계 시작 전 토큰 예산 예약, 실행 시간 제한, CLI별 최근 24시간 사용량 확인
- **업무 연동:** Redmine 일감 조회·담당자 변경·결과 보고, 화면 캡처 기반 기능 설명서 생성·첨부
- **자동 실행:** Windows 작업 스케줄러를 통한 주기 실행, 프로젝트별 저장소·프롬프트·예산 설정

토큰 사용량은 CLI 실행 후 정산하므로 실행 중 토큰 상한을 강제하지는 못합니다. 시간 제한과 단계 시작 전 예산 확인을 함께 적용했습니다.

기술: Python, SQLite, Codex CLI, Claude CLI, Redmine REST API, PowerShell

[사례 읽기 · 실행 기록 보기](https://kky.ai.kr/case/ai-pipeline)

### 수질연구모니터링

수질·기상·유량·위성 데이터를 한 지도에서 탐색하는 개인 연구용 플랫폼입니다.
수집 파이프라인부터 FastAPI 백엔드, 지도 화면, 배포·운영까지 직접 구성했습니다.

- 15종 이상의 공공 데이터 연계, 측정망 3,500여 지점 탐색
- 측정소별 마지막 수집 시점 관리와 재수집으로 지연 확정 데이터 누락 대응
- 실제 API 응답을 검증해 수집 범위와 배치 방식 조정
- 환경기준·결측률·이상치 정보를 함께 표시

[서비스](https://gqx.co.kr) · [공개 수집기 저장소](https://github.com/KIM0665/water-data-collectors)

서비스 저장소는 비공개이며, 수집기 일부를 공개했습니다.

## 기술

| 구분 | 기술 |
| --- | --- |
| 웹·앱 | Java, Spring MVC, MyBatis, Angular, TypeScript, Ionic |
| 데이터베이스 | MySQL, MariaDB, SQL |
| AI·데이터 서비스 | Python, FastAPI, PIL, OpenCV, 모델 서빙, 외부 AI API 연동 |
| 개발 작업 자동화 | AI CLI 단계 실행, SQLite 상태 관리, Redmine REST API, PowerShell |
| 개인 프로젝트 활용 | Google Earth Engine, Leaflet, MapLibre, Linux, nginx, GitHub Actions |

QGIS는 데이터 조회와 레이블 표시 등 기초 수준으로 사용합니다.
