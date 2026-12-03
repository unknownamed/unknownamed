# 프로젝트별 시연과 기여 기록

[프로필로 돌아가기](README.md)

## 수상 프로젝트

### [반입맞춤](https://github.com/unknownamed/banipmatch-public)

**스마트물류 문제해결 경진대회 2등 · 최우수상(창원특례시장상)**

컨테이너 반입 마감이 바뀌면 기존 배차와 조정안을 비교합니다. 담당자가 변경을 확정하면 일정이 바뀐 기사에게만 알립니다.

<a href="https://github.com/unknownamed/banipmatch-public/releases/download/competition-2026/banipmatch-presentation-demo.mp4"><img src="https://raw.githubusercontent.com/unknownamed/banipmatch-public/main/docs/readme/usage-flow.gif" width="720" alt="반입 마감 변경 확인에서 배차 조정과 기사 응답까지 이어지는 시연"></a>

[발표 시연 영상 · 56초](https://github.com/unknownamed/banipmatch-public/releases/download/competition-2026/banipmatch-presentation-demo.mp4) · [실험 결과](https://github.com/unknownamed/banipmatch-public/blob/main/docs/evaluation.md)

### [온기](https://github.com/unknownamed/ongi)

**2026 영원톤 2등** · 창원대 멋쟁이사자처럼 1기

청소년이 고민을 한 문장으로 적거나 주제를 고르면 공감 답변과 행동 카드를 받습니다. 어떤 행동을 해볼지, 기록으로 남길지는 사용자가 고릅니다.

<a href="https://github.com/unknownamed/ongi/blob/main/docs/presentation/demo.gif"><img src="https://raw.githubusercontent.com/unknownamed/ongi/main/docs/presentation/demo.gif" width="720" alt="온기에서 공감 답변을 읽고 행동 카드를 고르는 실제 시연"></a>

[서비스 체험](https://ongi-vercel.vercel.app) · [화면 시연](https://github.com/unknownamed/ongi#화면-시연) · [대회 소개와 일정](docs/competition/yeongwonthon-event.png)

### [M&C 부품 외관 검사 도우미](https://github.com/unknownamed/vietnam-inspection-public)

**하노이 글로벌 산학 해커톤 3등 · 최우수상(FPT코리아상)**

검수자가 부품 사진에서 다시 볼 위치를 지정하고 의견을 남깁니다. 사진의 번호와 검수 의견을 한국어·영어·베트남어 보고서에서 함께 확인할 수 있습니다.

<a href="https://github.com/unknownamed/vietnam-inspection-public/blob/main/docs/demo/inspection-ko.mp4"><img src="https://raw.githubusercontent.com/unknownamed/vietnam-inspection-public/main/docs/demo/inspection-demo.gif" width="720" alt="한국어 시연 영상 중 검사 부위를 검토하는 장면"></a>

[한국어 시연 영상](https://github.com/unknownamed/vietnam-inspection-public/blob/main/docs/demo/inspection-ko.mp4) · [검사 구현과 테스트](https://github.com/unknownamed/vietnam-inspection-public/blob/main/docs/implementation.md)

[대회 주최·행사 안내와 학교 기사](docs/competition/README.md)

## 수업 팀 프로젝트

<a id="사각사각"></a>

### [사각사각](https://github.com/unknownamed/SoftwareEngineering_team15_project_-Smart-Edu-Platform) · 학습 관리 플랫폼의 접근성·일정 개선

[<img src="assets/sagaksagak-desktop-demo.gif" width="720" alt="사각사각 실제 배포 서비스: 접근성 설정, 고대비, 학습 일정과 칸반 상태 변경">](https://sagaksagak-smart-edu.vercel.app/)

[기존 접근성 설정 기록 화면](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform/blob/main/screenshots/accessibility-settings/20260603-020-accessibility-settings-screen.png)

- **목표** 학습 계획·기록·복습을 이어 주는 앱을 더 다양한 사용자가 편하게 사용할 수 있도록 개선.
- **맡은 작업** 글자 크기·고대비·초등학생 친화 설정을 로그인 후 전체 화면에 적용. 본문 텍스트 읽어주기와 전역 `전체 읽기`를 정리하고, 주요 입력 화면으로 음성 입력 적용 범위를 확대. 일정 화면에 복습 알림 생성 패널을 배치.
- **확인** 접근성·일정 UI 개선 PR이 병합되었고, PR에 프론트엔드 검사와 테스트 결과가 기록되어 있습니다.

[서비스 보기](https://sagaksagak-smart-edu.vercel.app/) · [팀 시연 영상](https://www.youtube.com/watch?v=_CGbutTUGhk&t=380s) · [접근성·일정 개선 PR](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform/pull/209)

<a id="데이터-통신"></a>

### [데이터 통신](https://github.com/unknownamed/Data_Communication) · 분산 통신과 P2P 다운로드

기본 브랜치의 분산 저장 과제에서는 네 작업자가 24개 작업을 처리하고, 중단된 작업을 다시 배정하는 과정을 확인할 수 있습니다.

<img src="https://raw.githubusercontent.com/unknownamed/Data_Communication/main/docs/demo/walkthrough.gif" width="680" alt="네 작업자가 분산 저장 요청을 처리하고 남은 일을 재배정하는 실행 기록">

후속 P2P 과제에서는 Peer가 필요한 파일 조각을 골라 병렬로 내려받고, 중단 후 복귀하면 Tracker에 다시 등록하도록 구현했습니다. [병합된 P2P 구현 PR #47](https://github.com/He6venly/Data_Communication/pull/47)

<a id="수업-오픈소스"></a>

### [오픈소스 소프트웨어 실습](https://github.com/unknownamed/2025OSSW)

팀 저장소의 이슈를 포크에서 수정하고 PR을 통해 병합하는 협업 과정을 실습했습니다. [병합된 PR #4](https://github.com/Dicaf25/2025OSSW/pull/4)

<a id="이미지-캡셔닝"></a>

### [이미지 캡셔닝](https://github.com/unknownamed/ImageProcessing_Team7)

사진을 넣으면 모델이 영어로 한 문장을 만듭니다. 저는 문장 후보를 고르는 Beam Search와, 단어를 생성할 때 모델이 사진의 어디를 보았는지 표시하는 기능을 구현했습니다.

<img src="assets/image-processing-attention-demo.gif" width="720" alt="사진에 대한 영어 설명을 생성하고 단어별로 주목한 위치를 표시하는 시연">

**실험 결과** · 팀이 비교한 네 설정 가운데 EVA-02가 세 평가 지표에서 가장 높았습니다. 예를 들어 생성 문장이 사람이 쓴 설명과 얼마나 비슷한지 측정하는 CIDEr-D는 기본 ResNet-101의 **0.7508**에서 EVA-02의 **1.0616**으로 높아졌습니다. 위 시연은 공개 사진 64장으로 별도 재학습한 모델의 동작입니다.

[전체 그래프 확대](assets/image-processing-experiment-results.png) · [팀 실험 기록](https://github.com/Pongchi/ImageProcessing_Team7/blob/master/experiments.md) · [시연 조건](docs/image-processing-demo.md) · [기여 커밋](https://github.com/Pongchi/ImageProcessing_Team7/commit/de733d7d759147a2af515a2968b30650c12cb87d)

### C 팀 과제

- **[Nuguri](https://github.com/unknownamed/nuguri)** — C 콘솔 게임의 점프·충돌 오류와 Windows 화면 출력 성능 개선. [커밋](https://github.com/Gongdang0314/nuguri/commit/2d8d2cf05207a56ca1b51a0392ff4f824027607f)
- **[Diablo](https://github.com/unknownamed/diablo)** — C 텍스트 게임의 퀘스트·입력 처리와 실행 오류 수정. [커밋 기록](https://github.com/Gongdang0314/diablo/commits/main/?author=unknownamed)
- **[Makepic](https://github.com/unknownamed/makepic)** — 텍스트 기반 그림판 팀 과제.

## 협업 프로젝트

### [W.A.V.E](https://github.com/unknownamed/wave-barrier-free-gyeongnam) · 경남 무장애 여행 플래너

한국관광공사 관광데이터 활용 공모전 참가 · 미수상.

[<img src="assets/wave-desktop-demo.gif" width="720" alt="W.A.V.E 배포 서비스의 PC 화면: 편의시설 선택, 여행지 검색, 근거 확인, 일정과 나루">](https://wave-barrier-free-gyeongnam.vercel.app/)

- **목표** 필요한 편의시설을 기준으로 여행지를 찾고 일정까지 계획하는 웹 서비스.
- **맡은 작업** AI 여행 도구 28개를 일정·지도·저장 화면에 연결하고, 화면을 오가도 입력과 여행 상태가 유지되도록 개선. 공개 시연용 일정과 여행집도 운영 DB에 연결.
- **결과** 로그인 없이 살펴볼 수 있는 예시 일정 5건과 사진 코스 예시 3건을 제공.

[서비스 보기](https://wave-barrier-free-gyeongnam.vercel.app/) · [일정 화면](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/blob/main/docs/screenshots/wave-planner-itinerary-mobile.png) · [여행 도구 연결 PR](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/742) · [시연 자료 PR](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/752)

### [Living Visetos](https://github.com/unknownamed/living-visetos) · 개인화 패턴 키오스크

창원대 멋쟁이사자처럼 1기 활동으로 2026년 8월 25일 코엑스 마곡에서 열린 **멋쟁이사자처럼 대학 14기 중앙 해커톤**에 참가했습니다. 팀 빽빽한하마 · 미수상. [행사 안내](https://coexmagok.co.kr/exhibitions/멋쟁이사자처럼-대학-14기-중앙-해커톤/)

[<img src="assets/living-visetos-pattern-demo.gif" width="720" alt="Living Visetos 로컬 데모: 입력 색상 추출, 패턴 타일 생성, 3D 가방 적용">](https://github.com/unknownamed/living-visetos)

저장소의 모의 카메라 데모를 직접 실행한 PC 화면: 특징값·색상 → L1 패턴 타일 → 3D 가방 적용. 실제 관객용 무대는 세로형 키오스크입니다.

- **목표** 관객의 색·움직임·리듬으로 고유 패턴을 만들고 가방에 적용하는 체험.
- **맡은 작업** `FeatureSeed`를 받아 1024×1024 패턴 타일을 만드는 F-02 엔진 구현. 움직임에 따른 반복 밀도, 리듬에 따른 모티프 변화, 입력 색상과 세션별 변주를 반영.
- **결과** 같은 시드로 같은 패턴을 재현하고, 생성한 타일을 실루엣·가방 화면에 전달.

[패턴 생성 코드](https://github.com/unknownamed/living-visetos/tree/HEAD/src/pattern) · [로컬 데모 실행 방법](https://github.com/unknownamed/living-visetos#실행)

### [LG AX 해커톤](https://github.com/unknownamed/lg-ax-2026) · 상품기획 에이전트

주방 가전 기획자가 고객 후기와 기존 제품 사양을 대조하고, 근거를 확인하며 개선안을 작성하는 도구입니다. 국립창원대 LG AX 해커톤에 참가했습니다(미수상).

<img src="https://raw.githubusercontent.com/unknownamed/lg-ax-2026/main/docs/demo/walkthrough.gif" width="680" alt="시험용 자료로 후기와 제품 정보를 대조하고 기획 요청을 입력하는 화면">

기획안에서 일부 항목을 다시 생성할 때, 수정 횟수가 한도를 넘거나 오류가 없는 이웃 항목까지 삭제되던 문제를 고쳤습니다. 원문 근거와 비교·요약을 보존하는 변경이 팀 저장소에 병합됐습니다. [구현 PR #251](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/251)

같은 대회의 하네스에는 CLI가 만든 표·이미지·HTML을 한 화면에서 보는 로컬 뷰어를 제안했습니다. 해당 PR은 병합 없이 종료됐습니다. [하네스 포크](https://github.com/unknownamed/lg-ax-harness) · [뷰어 제안 PR #7](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-harness/pull/7) · [팀 배포 패키지](https://github.com/unknownamed/lg-ax-agent)

### [부스락 · BoothLock](https://github.com/unknownamed/boothlock-server)

국립창원대학교 **W.C.C.(Wolf Campus Crew) 창업동아리**에서 만든 축제 부스용 QR 주문 서버입니다. 손님이 테이블의 QR로 주문하면 운영자가 주문과 입금을 확인하는 흐름을 설계했습니다. [학교 창업동아리 안내](https://mobileapp.changwon.ac.kr/board/detail.do?bno=4404&cateno=null&midx=57&pageIndex=1&postno=1416806)

<img src="https://raw.githubusercontent.com/unknownamed/boothlock-server/d837f4b2c716763f2f03d68a6d693eb8e54ab609/docs/demo/walkthrough.gif" width="350" alt="점포명을 변경하고 손님 화면에서 달빛 축제 부스를 확인하는 시연">

- **맡은 작업** 계정·부스 도메인과 저장 계층을 구현. 부스 설정 API에서 관리자와 직원의 변경 권한을 구분하고 계좌 변경 이력을 같은 트랜잭션에 기록.
- **결과** 관리자 변경은 허용하고 직원의 계좌 변경은 거부하는 권한 검증, 빈 요청 검증, 동일 값 재요청 처리를 확인.

[계정·부스 도메인 PR](https://github.com/hong0527/boothlock-server/pull/1) · [부스 설정 API PR](https://github.com/hong0527/boothlock-server/pull/6)

### [창원시 AI·데이터 활용 공모전](docs/competition/changwon-ai-data.md)

누비자 대여 기록 441만여 건을 월별로 집계하자 7월 자료가 비어 있었습니다. 이용량이 적었던 달과 자료가 빠진 달을 구분해 계절별 비교가 가능한지 검토했습니다. [창원시 공모 안내](https://www.mokpo.ac.kr/bbs/www/148/126802/download.do)

## 개인 학습·실습

| 분야 | 실습 저장소 |
| --- | --- |
| 웹·API | [Django 블로그](https://github.com/unknownamed/Django-Girls-tutorial-follow) → [REST API 구현](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework) → [ViewSet 리팩터링](https://github.com/unknownamed/Django-REST-Framework-Refactoring)<br>[Focus Todos](https://github.com/unknownamed/Full-stack-CRUD-App-Deployment) · [Spring 운동 기록 API](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot) · [REST 설계 노트](https://github.com/unknownamed/Understanding-REST-API) |
| 데이터·머신러닝 | [해충 이미지 분류](https://github.com/unknownamed/Deep-Learning-Basics) · [MariaDB 실습 보고서](https://github.com/unknownamed/SQL-Exercise-Report) |
| 네트워크 | [TCP·UDP 에코 서버와 전송 속도 실험](https://github.com/unknownamed/Basic-TCP-and-UDP-Implementation) |
| C 프로그래밍 | [콘솔 테트리스](https://github.com/unknownamed/Tetris-implemented-in-C) |
| Git·오픈소스 | [Git 연습장](https://github.com/unknownamed/Git-GitHub-playground) · [명령어별 실습](https://github.com/unknownamed/Git-practice) · [Git·GitHub 참고서](https://github.com/unknownamed/Git-GitHub-Quick-Reference-Guide) · [오픈소스 소프트웨어 실습](https://github.com/unknownamed/2025opensrcsw) |

### [C 테트리스](https://github.com/unknownamed/Tetris-implemented-in-C) · 콘솔 게임

[<img src="assets/tetris-console-demo.gif" width="720" alt="C 테트리스 실제 실행: 게임 시작, 이동과 회전, 즉시 낙하, 종료와 기록 조회">](https://github.com/unknownamed/Tetris-implemented-in-C)

**C · Windows 콘솔** — 게임 시작 → 이동·회전·즉시 낙하 → 종료 → 기록 조회. 원본 C 소스를 컴파일하고 실제 콘솔 출력과 키 입력을 GIF로 기록했습니다.

[프로젝트·빌드 방법](https://github.com/unknownamed/Tetris-implemented-in-C) · [실행 환경](https://github.com/unknownamed/Tetris-implemented-in-C/blob/master/docs/demo-capture.md)

### [Workout REST API](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot) · 운동 기록 API

[<img src="assets/spring-workout-api-demo.gif" width="720" alt="Spring 운동 기록 API 실제 요청 응답: 생성, 목록 조회, 수정, 상세 조회와 삭제">](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot)

**Java 17 · Spring Boot · H2** — 기록 생성(201) → 조회 → 수정 → 삭제(204). JAR를 빌드·실행한 뒤 받은 실제 HTTP 요청·응답을 화면에 담았습니다.

[프로젝트·API 명세](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot) · [빌드·실행 환경](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot/blob/main/docs/demo-capture.md)
