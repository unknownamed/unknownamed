# 황대겸 | 프로젝트 포트폴리오

AI 검사 결과를 검수자가 확인하는 화면, 배차 변경을 기사에게 전달하는 서비스, 청소년이 일상의 고민을 표현하는 웹 앱을 팀과 함께 만들었습니다.

[수상 프로젝트](#수상-프로젝트) · [협업 프로젝트](#협업-프로젝트) · [개인 프로젝트](#개인-프로젝트) · [전체 저장소](https://github.com/unknownamed?tab=repositories) · [작성한 PR](https://github.com/pulls?q=is%3Apr+author%3Aunknownamed)

## 수상 프로젝트

| [반입맞춤](https://github.com/unknownamed/banipmatch-public) | [온기](https://github.com/unknownamed/ongi) | [M&C 부품 외관 검사 도우미](https://github.com/unknownamed/vietnam-inspection-public) |
| :--- | :--- | :--- |
| [![반입맞춤의 배차 변경 비교 화면](https://raw.githubusercontent.com/unknownamed/banipmatch-public/main/docs/readme/readme-2-compare.png)](https://github.com/unknownamed/banipmatch-public#readme) | [![온기에서 고민에 맞는 행동 카드를 고르는 시연](https://raw.githubusercontent.com/unknownamed/ongi/main/docs/presentation/demo.gif)](https://github.com/unknownamed/ongi#readme) | [![검사 보고서에 표시된 금속 부품의 검토 부위](https://raw.githubusercontent.com/unknownamed/vietnam-inspection-public/main/docs/demo/inspection-regions.png)](https://github.com/unknownamed/vietnam-inspection-public/blob/main/docs/demo/inspection-ko.mp4) |
| 컨테이너 반입 마감이 바뀌면 영향을 받는 배차를 찾아 조정합니다. | 고민을 한 문장으로 적고 오늘 해볼 행동 하나를 고릅니다. | 사진에서 검토 부위를 지정하고 의견을 다국어 검사 보고서에 남깁니다. |
| 스마트물류 문제해결 경진대회<br>**2등 · 최우수상 · 창원특례시장상** | 영원톤<br>**2등** | 하노이 글로벌 산학 해커톤<br>**3등 · 최우수상 · FPT코리아상** |
| [배차 시연](https://github.com/unknownamed/banipmatch-public/blob/main/docs/readme/usage-flow.gif) | [공식 대회 소개 캡처](docs/competition/yeongwonthon-event.png) | [한국어 시연 영상](https://github.com/unknownamed/vietnam-inspection-public/blob/main/docs/demo/inspection-ko.mp4) |

[대회 주최·행사 안내와 학교 기사 모음](docs/competition/README.md)

## 협업 프로젝트

### [W.A.V.E](https://github.com/jeongiryang/wave-barrier-free-gyeongnam) · 경남 무장애 여행 플래너

[![W.A.V.E 배포 서비스의 PC 화면: 편의시설 선택, 여행지 검색, 근거 확인, 일정과 나루](assets/wave-desktop-demo.gif)](https://wave-barrier-free-gyeongnam.vercel.app/)

실제 배포 화면(16:9): 편의시설 선택 → 여행지·편의 근거 확인 → 일정·지도 → 나루의 일정 수정 도구.

- **목표:** 필요한 편의시설을 기준으로 여행지를 찾고 일정까지 계획하는 웹 서비스.
- **맡은 작업:** AI 여행 도구 28개를 일정·지도·저장 화면에 연결하고, 화면을 오가도 입력과 여행 상태가 유지되도록 개선. 공개 시연용 일정과 여행집도 운영 DB에 연결.
- **결과:** 로그인 없이 살펴볼 수 있는 예시 일정 5건과 사진 코스 예시 3건을 제공.

[내 포크](https://github.com/unknownamed/wave-barrier-free-gyeongnam) · [서비스 보기](https://wave-barrier-free-gyeongnam.vercel.app/) · [일정 화면](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/blob/main/docs/screenshots/wave-planner-itinerary-mobile.png) · [여행 도구 연결 PR](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/742) · [시연 자료 PR](https://github.com/jeongiryang/wave-barrier-free-gyeongnam/pull/752)

### [사각사각](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform) · 학습 관리 플랫폼의 접근성·일정 개선

[![사각사각 실제 배포 서비스: 접근성 설정, 고대비, 학습 일정과 칸반 상태 변경](assets/sagaksagak-desktop-demo.gif)](https://sagaksagak-smart-edu.vercel.app/)

시연 계정으로 직접 실행한 PC 화면(16:9): 접근성 설정·고대비 적용 → 학습 일정 등록 확인 → 일정과 연결한 칸반 태스크의 TODO → IN_PROGRESS → DONE 변경.

[기존 접근성 설정 기록 화면](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform/blob/main/screenshots/accessibility-settings/20260603-020-accessibility-settings-screen.png)

- **목표:** 학습 계획·기록·복습을 이어 주는 앱을 더 다양한 사용자가 편하게 사용할 수 있도록 개선.
- **맡은 작업:** 글자 크기·고대비·초등학생 친화 설정을 로그인 후 전체 화면에 적용. 본문 텍스트 읽어주기와 전역 `전체 읽기`를 정리하고, 주요 입력 화면으로 음성 입력 적용 범위를 확대. 일정 화면에 복습 알림 생성 패널을 배치.
- **확인:** 접근성·일정 UI 개선 PR이 병합되었고, PR에 프론트엔드 검사와 테스트 결과가 기록되어 있습니다.

[서비스 보기](https://sagaksagak-smart-edu.vercel.app/) · [팀 시연 영상](https://www.youtube.com/watch?v=_CGbutTUGhk&t=380s) · [접근성·일정 개선 PR](https://github.com/jeongiryang/SoftwareEngineering_team15_project_-Smart-Edu-Platform/pull/209)

### [Living Visetos](https://github.com/unknownamed/living-visetos) · 개인화 패턴 키오스크

[![Living Visetos 로컬 데모: 입력 색상 추출, 패턴 타일 생성, 3D 가방 적용](assets/living-visetos-pattern-demo.gif)](https://github.com/unknownamed/living-visetos)

저장소의 모의 카메라 데모를 직접 실행한 PC 화면: 특징값·색상 → L1 패턴 타일 → 3D 가방 적용. 실제 관객용 무대는 세로형 키오스크입니다.

- **목표:** 관객의 색·움직임·리듬으로 고유 패턴을 만들고 가방에 적용하는 체험.
- **맡은 작업:** `FeatureSeed`를 받아 1024×1024 패턴 타일을 만드는 F-02 엔진 구현. 움직임에 따른 반복 밀도, 리듬에 따른 모티프 변화, 입력 색상과 세션별 변주를 반영.
- **결과:** 같은 시드로 같은 패턴을 재현하고, 생성한 타일을 실루엣·가방 화면에 전달.

[패턴 생성 코드](https://github.com/unknownamed/living-visetos/tree/HEAD/src/pattern) · [로컬 데모 실행 방법](https://github.com/unknownamed/living-visetos#실행)

### [LG AX 해커톤](https://github.com/unknownamed/lg-ax-2026) · 상품기획 에이전트

기획안에서 일부 항목을 다시 생성할 때, 수정 횟수가 한도를 넘거나 오류가 없는 이웃 항목까지 삭제되던 문제를 고쳤습니다. 원문 근거와 비교·요약을 보존하는 변경이 팀 저장소에 병합됐습니다. [구현 PR #251](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/251)

같은 대회의 하네스에는 CLI가 만든 표·이미지·HTML을 한 화면에서 보는 로컬 뷰어를 제안했습니다. 해당 PR은 병합 없이 종료됐습니다. [하네스 포크](https://github.com/unknownamed/lg-ax-harness) · [뷰어 제안 PR #7](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-harness/pull/7) · [팀 배포 패키지](https://github.com/unknownamed/lg-ax-agent)

### [Boothlock Server](https://github.com/hong0527/boothlock-server) · 축제 부스 QR 주문 서버

- **목표:** 짧은 기간 운영하는 축제 부스의 계정과 부스 설정을 관리하는 서버.
- **맡은 작업:** 계정·부스 도메인과 저장 계층을 구현. 부스 설정 API에서 관리자와 직원의 변경 권한을 구분하고 계좌 변경 이력을 같은 트랜잭션에 기록.
- **결과:** 관리자 변경은 허용하고 직원의 계좌 변경은 거부하는 권한 검증, 빈 요청 검증, 동일 값 재요청 처리를 확인.

[계정·부스 도메인 PR](https://github.com/hong0527/boothlock-server/pull/1) · [부스 설정 API PR](https://github.com/hong0527/boothlock-server/pull/6)

<details>
<summary>수업 협업 프로젝트 · 네트워크, 이미지 처리, C, 오픈소스</summary>

### [데이터 통신](https://github.com/unknownamed/Data_Communication) · 분산 통신과 P2P 다운로드

Peer가 필요한 파일 조각을 골라 병렬로 내려받고, 중단 후 복귀하면 Tracker에 다시 등록하도록 구현했습니다. [병합된 P2P 구현 PR #47](https://github.com/He6venly/Data_Communication/pull/47)

### [오픈소스 소프트웨어 실습](https://github.com/unknownamed/2025OSSW)

팀 저장소의 이슈를 포크에서 수정하고 PR을 통해 병합하는 협업 과정을 실습했습니다. [병합된 PR #4](https://github.com/Dicaf25/2025OSSW/pull/4)

### [Image Processing Team 7](https://github.com/Pongchi/ImageProcessing_Team7) · 이미지 캡셔닝과 Attention 시각화

[![원본 코드를 실행한 이미지 캡셔닝 시연: 강아지와 기차 사진의 캡션 생성과 단어별 Attention](assets/image-processing-attention-demo.gif)](docs/image-processing-demo.md)

**실제 코드 실행 GIF(16:9)** — 이미지 입력 → Beam Search 캡션 생성 → 단어별 Attention 확인. 공개 사진 64장으로 소규모 재학습하고, 학습에 사용한 사진에서 동작을 확인한 시연입니다.

[시연 조건·실행 기록](docs/image-processing-demo.md) · [정지 이미지](assets/image-processing-attention-demo.png)

<details>
<summary>기존 실험 결과 비교</summary>

[![Image Processing Team 7의 실제 저장된 실험 기록: 네 가지 설정의 평가 점수와 생성 캡션](assets/image-processing-experiment-results.png)](https://github.com/Pongchi/ImageProcessing_Team7/blob/master/experiments.md)

**저장된 실험 결과(16:9)** — 모델·학습률 설정 4종의 BLEU-4·METEOR·CIDEr-D와 생성 캡션을 정리했습니다. 기존 결과 파일을 시각화한 정적 이미지입니다.

</details>

- **맡은 작업:** Beam Search 추론, 평가 지표 계산, 단어별 Attention 히트맵과 샘플 통합 시각화 구현.

[실험 기록](https://github.com/Pongchi/ImageProcessing_Team7/blob/master/experiments.md) · [생성 캡션](https://github.com/Pongchi/ImageProcessing_Team7/blob/master/results/generated_baseline2.csv) · [기여 커밋](https://github.com/Pongchi/ImageProcessing_Team7/commit/de733d7d759147a2af515a2968b30650c12cb87d)

- **[Nuguri](https://github.com/Gongdang0314/nuguri)** — C 콘솔 게임의 점프·충돌 오류와 Windows 화면 출력 성능 개선. [커밋](https://github.com/Gongdang0314/nuguri/commit/2d8d2cf05207a56ca1b51a0392ff4f824027607f)
- **[Diablo](https://github.com/Gongdang0314/diablo)** — C 텍스트 게임의 퀘스트·입력 처리와 실행 오류 수정. [커밋 기록](https://github.com/Gongdang0314/diablo/commits/main/?author=unknownamed)
- **[Makepic](https://github.com/Gongdang0314/makepic)** — 텍스트 기반 그림판 팀 과제.

</details>

## 개인 프로젝트

| 분야 | 프로젝트와 자료 |
| --- | --- |
| 네트워크 | [TCP·UDP 에코 통신과 전송 속도 실험](https://github.com/unknownamed/Basic-TCP-and-UDP-Implementation) · 실제 콘솔 시연과 실험 보고서 |
| 데이터·머신러닝 | [SQL 실습 보고서](https://github.com/unknownamed/SQL-Exercise-Report) · [해충 이미지 분류와 학습 노트](https://github.com/unknownamed/Deep-Learning-Basics) |
| 웹 개발 | [Focus Todos](https://github.com/unknownamed/Full-stack-CRUD-App-Deployment) · [Django 블로그](https://github.com/unknownamed/Django-Girls-tutorial-follow) → [REST API](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework) → [리팩터링](https://github.com/unknownamed/Django-REST-Framework-Refactoring) |
| 개발 기초 | [REST API 노트](https://github.com/unknownamed/Understanding-REST-API) · [Git 명령 실습](https://github.com/unknownamed/Git-practice) · [Git 참고서](https://github.com/unknownamed/Git-GitHub-Quick-Reference-Guide) · [Git 연습장](https://github.com/unknownamed/Git-GitHub-playground) · [오픈소스 실습](https://github.com/unknownamed/2025opensrcsw) |

### [C 테트리스](https://github.com/unknownamed/Tetris-implemented-in-C) · 콘솔 게임

[![C 테트리스 실제 실행: 게임 시작, 이동과 회전, 즉시 낙하, 종료와 기록 조회](assets/tetris-console-demo.gif)](https://github.com/unknownamed/Tetris-implemented-in-C)

**C · Windows 콘솔** — 게임 시작 → 이동·회전·즉시 낙하 → 종료 → 기록 조회. 원본 C 소스를 컴파일하고 실제 콘솔 출력과 키 입력을 16:9 GIF로 정리했습니다.

[프로젝트·빌드 방법](https://github.com/unknownamed/Tetris-implemented-in-C) · [실행 환경](https://github.com/unknownamed/Tetris-implemented-in-C/blob/master/docs/demo-capture.md)

### [Workout REST API](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot) · 운동 기록 API

[![Spring 운동 기록 API 실제 요청 응답: 생성, 목록 조회, 수정, 상세 조회와 삭제](assets/spring-workout-api-demo.gif)](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot)

**Java 17 · Spring Boot · H2** — 기록 생성(201) → 조회 → 수정 → 삭제(204). JAR를 빌드·실행한 뒤 받은 실제 HTTP 요청·응답을 16:9 화면으로 구성했습니다.

[프로젝트·API 명세](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot) · [빌드·실행 환경](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot/blob/main/docs/demo-capture.md)
