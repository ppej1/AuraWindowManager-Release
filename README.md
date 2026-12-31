# Aura Window Manager (for Android XR / XREAL Aura)

<p align="center">
  <strong>Android XR (XREAL Aura) 전용 올인원 플로팅 컨트롤 허브 · 런처 · 창 크기/시스템 관리자</strong><br>
  <em>All-in-one floating Control Hub, Launcher, and Window/System Manager built for Android XR (XREAL Aura).</em>
</p>

<p align="center">
  <a href="https://github.com/ppej1/AuraWindowManager-Release/releases/latest/download/AuraWindowManager-v1.0.12.apk">
    <img src="https://img.shields.io/badge/Download-v1.0.12%20APK%20(3.94%20MB)-0A84FF?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK">
  </a>
  <img src="https://img.shields.io/badge/Android%20XR-API%2033%2B-34C759?style=for-the-badge" alt="Android XR">
  <a href="https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api">
    <img src="https://img.shields.io/badge/Powered%20by-Shizuku-8E8DFF?style=for-the-badge" alt="Shizuku">
  </a>
  <img src="https://img.shields.io/badge/Languages-KO%20%7C%20EN%20%7C%20JA-FF9F0A?style=for-the-badge" alt="KO EN JA">
</p>

---

![Aura Window Manager Hub - AMOLED Black](media/hub_amoled.png)

## 🎬 핵심 기능 실기 시연 / Live XR Demos

### ▶ YouTube 풀버전 HD 시연 영상 (Full HD Demos on YouTube)

| 전체 핵심 기능 시연 (Full Showcase — 4 Chapters) | 테마 10종 & 4가지 레이아웃 전환 (Themes & Layouts) |
| :---: | :---: |
| [![Watch Full Demo on YouTube](https://img.youtube.com/vi/r5mHnxJLmjs/hqdefault.jpg)](https://youtu.be/r5mHnxJLmjs) | [![Watch Themes & Layouts Demo on YouTube](https://img.youtube.com/vi/b4uy1RJFcSY/hqdefault.jpg)](https://youtu.be/b4uy1RJFcSY) |
| [![YouTube](https://img.shields.io/badge/YouTube-전체%20시연%20보기-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/r5mHnxJLmjs) | [![YouTube](https://img.shields.io/badge/YouTube-테마·레이아웃%20시연-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/b4uy1RJFcSY) |

---

### 1. 다른 앱 창 크기 자유 변경 & 종료 후 재실행 시 자동 복원
> 앱 창 크기를 세로폰(`540×960`) · 울트라와이드(`1840×780`) 등 원하는 비율로 즉시 변경하고, **앱을 완전히 종료했다가 다시 켜도 저장된 크기로 자동 복원**합니다.  
> *Freely resize any app window (Portrait, Square, Ultrawide, Custom) and automatically restore its saved size whenever relaunched.*

![Window Size Resize & Auto-Restore Demo](media/demo_01_window_size.gif)

### 2. 허브 커스터마이즈 & 메인 화면 길게 눌러 드래그 앤 드롭 순서 변경
> 즐겨찾기 앱 · 묶음 실행 · 빠른 설정 · 시스템 정보 보드를 자유롭게 추가/편집하고, **메인 화면에서 길게 눌러 드래그 앤 드롭**으로 원하는 위치까지 한 번에 이동할 수 있습니다.  
> *Add Favorites, Quick Settings, and Board metrics, then long-press & drag directly on the Hub to reorder them freely.*

![Hub Customize & Drag-and-Drop Reorder Demo](media/demo_02_hub_drag.gif)

### 3. 5창 초과 시 앱 보호 우선순위 (`🔒 #1~#4`) & 무중단 허브 열기
> Android XR의 최대 5개 동시 실행 제한에서도 중요한 앱에 **`🔒 보호 유지`**를 켜고 **`#1~#4` 우선순위**를 지정해 두면, 새 앱을 열어도 보호 중인 앱이 꺼지지 않습니다. **상단 알림바** 또는 **빠른 설정 `Aura Hub` 타일**로 허브를 열면 보호 앱 4개가 최소화 없이 그대로 유지되며, 허브를 닫으면 밀려났던 앱이 자동 복원됩니다.  
> *Assign `#1–#4` protection priorities (`🔒`) so protected apps stay alive under Android XR's 5-window cap. Open Aura via the notification bar or `Aura Hub` Quick Settings tile to keep all 4 protected apps uninterrupted, and automatically restore the evicted app when Aura closes.*

![5-Window Cap App Protection Demo](media/demo_03_protect_6th.gif)

---

## ✨ 주요 기능 / Key Features

### 1. 올인원 컨트롤 허브 & 런처 (Control Hub & Launcher)
- **실시간 시스템 정보 보드**: 시간·날짜, CPU/GPU 사용률, RAM, 저장공간, 업타임, Wi-Fi 상세(SSID/신호/링크속도/IP), 배터리 전력·전압·전류, **세부 온도 센서 6종**(CPU · GPU · NPU · XR 본체 · 글래스 프레임 · 배터리), **XR/글래스·퍽 센서 7종**(글래스 NTC 온도 · 조도 · 착용 감지 · 회전 각도 `Y/P` · 팬 RPM · 퍽 기울기 · XR FPS)
- **허브 상태 갱신 최적화**: 시계 1초 갱신, 허브 데이터·실행 앱 상태 3초 갱신; 허브 백그라운드 시 일시 중지 및 SystemUI 타일 전체 덤프 반복 방지
- **빠른 설정 (Quick Settings — OS 네이티브 제어 · 2D 게이지 바 · 레이아웃별 개별 저장)**:
  - **게이지 바 3종 (안경 조광 0~4단계 · 화면 밝기 · 미디어 음량)**: 가로(`2×1`) / 세로(`1×2`) 방향 전환 지원, 세로 게이지 옆에 1×1 일반 버튼 2개가 빈 공간 없이 자동 배치
    - **게이지 바 안쪽 (탭 · 드래그)**: 좌우(가로) / 상하(세로)로 값만 즉시 조절 (타일 이동·설정창 간섭 없음)
    - **아이콘 짧게 탭**: `0 ↔ 100%` 즉시 토글 (조광 `0↔4`, 밝기 `1%↔100%`, 음량 `음소거↔해제`)
    - **바깥 프레임 · 아이콘 길게 누르기**: 제자리 → 가로/세로 방향 설정 팝업 / 드래그 → 타일 위치 재배치
  - **레이아웃별 배치 개별 저장**: 세로·가로·일반·대형 모드마다 빠른 설정 순서 및 게이지 방향을 각각 독립 저장
  - **OS 스타일 길게 누르기 & 이동 모드 자동 재정렬**: Wi-Fi·블루투스·비행기 모드 등 타일 길게 누르기로 OS 설정 화면 바로 이동; `[이동 모드]` 길게 누르기로 각도(`Y: 5~180°`, `P: 5~90°`)·반응 시간(`0.01~5.00초`)을 개인 환경에 맞게 지정해 이동 모드 중 자동 화면 재정렬
  - **기본 · XR · 서드파티 타일**: Wi-Fi, 블루투스, 비행기 모드, 방해 금지, 위치, 자동 회전, 강제 다크, 야간 모드, 마이크 차단, 화면 전송, 스크린샷, 화면 녹화, **입체 뷰, 이동 모드, 화면 재정렬, 바닥, 모든 창 내리기(홈), 색상 반전, 색상 보정** + **액티비티 바로가기 타일 추가** + **실시간 자막 · TV 리모컨 · Quick Share 등 서드파티 앱 타일 자동 탐색**
- **즐겨찾기 앱 · 전체 앱 목록 · 묶음 실행 (Multi-Launch Groups — 최대 5개)**:
  - **즐겨찾기 드래그 제외**: 메인 화면에서 즐겨찾기 앱을 길게 눌러 드래그하면 `[+ 앱 추가]` 버튼이 `[여기에 놓아 제외]`로 전환되어 바로 제외 가능
  - **전체 앱 목록 길게 누르기**: 짧게 탭해 실행, 길게 눌러 **앱 정보 / 앱 삭제** 팝업 표시
  - 신규 설치 앱 실시간 반영 및 즐겨찾기/앱 목록 통일 (삼성 인터넷 등 누락 해소)
  - 자주 쓰는 앱 **2~5개**를 **순서 · 앱별 창 크기 · 보호 우선순위**까지 함께 묶어 원터치 실행 (실행 중인 앱 조합 바로 묶음 저장/기존 묶음 갱신 시 Aura 포함 여부 선택; 포함하면 현재 포커스 순위·창 크기·보호 상태 저장/복원 · 묶음 복사 · **1:1 앱 교체 시 크기/순서/보호 승계** · 이미 열려 있는 앱은 기본 유지하며 연결 끊김 없이 순서만 정렬 · 공간 XR 앱 기본 자동 제외 + `제외 앱 관리` 수동 허용/제외)
- **실행 중인 앱 관리 · 앱별 음소거 · 무중단 포커스 · 보호 우선순위(`#1~#4`) · 24종+커스텀 프리셋**:
  - **앱별 음소거(`🔇`) 및 우측 정렬 통일**: 실행 중인 앱 카드에서 개별 앱 음소거 지원, 전 모드에서 제어 버튼(`교체 · #순위 · ▲/▼ · 🔇 · 🔒 · 크기 · ×`) 우측 정렬 통일
  - **OS 수준 무재시작 포커스(`moveTaskToFront`)**: PC 커넥트·넷플릭스 재생 중에도 포커스 전환 시 연결/재생 끊김 없음
  - **실행 앱 교체 및 안정적 슬롯 정렬**: 앱 교체 시 같은 슬롯과 보호 잠금을 승계하고, 앱 실행·종료·교체 후 역순 포커스와 화면 재정렬 수행
  - **보호 우선순위 (`#1~#4` · `▲`/`▼`) & 자동 순위 관리**: 4개 보호 중 새 앱 보호 시 기존 4순위 자동 해제; Aura가 5번째 앱에 양보할 때 보호 역순 포커스 갱신으로 `#1` 최상위 보호
  - **무중단 허브 열기 (`Aura Hub` 빠른 설정 타일 / 상단 알림바) & 자동 복원**: 5창 상태에서 상단 알림바 `허브 열기 (보호 유지)` 또는 빠른 설정 `Aura Hub` 타일로 열면 비보호 앱 1개만 먼저 닫아 **보호 앱 4개 전부 최소화 없이 유지**, Aura를 닫으면 밀려났던 앱 자동 복원 (`4-2` 설정 토글)
  - **24종 + 사용자 커스텀 크기 프리셋**: `전체` · `⭐ 즐겨찾기(사용량 자동 정렬)` · `포트레이트/스퀘어/와이드/파노라마` × `소/중/대` 2축 필터, **기본 카테고리 저장**, 21:9/32:9 파노라마 및 세로+ 프리셋 추가, 실행 중인 앱의 현재 수동 크기를 자동 분류와 함께 커스텀 프리셋으로 등록
  - **일괄 크기 적용 (`일괄 크기`)**, **자동 화면 재정렬(기본 ON)**, 개별 종료 및 **모두 종료**, 가로모드 컴팩트 카드 & 1줄 액션 버튼
- **알림 센터**: 탭으로 앱 열기, 좌/우 스와이프 삭제, 길게 눌러 앱 알림 설정 이동

### 2. 4가지 반응형 레이아웃 모드 (4 Responsive Layout Modes)
상단 창 크기 프리셋 버튼 5종으로 원터치 전환:
- **일반 / 대형 모드 (Standard / Large)**: 일반 2열·대형 3열 시스템 보드와 즐겨찾기, 실행 앱·알림 영역을 배치
- **가로 태스크바 모드 (Horizontal Taskbar)**: 헤더 2행과 좌측 세로 탭 레일, 우측 메인 영역 구성
- **세로 허브 모드 (Portrait Hub)**: 보드·빠른 설정·즐겨찾기·실행·알림을 아이콘 서브탭으로 전환하고, 필요한 높이에 맞춰 보드 영역 확장
- **창 크기 자동 반응**: 가로 폭/높이에 맞춰 레이아웃과 보드 열 수를 조정

| 가로 태스크바 모드 (Horizontal Taskbar) |
| :---: |
| ![Horizontal Taskbar](media/layout_landscape.png) |

| 세로 허브 모드 (Portrait Hub) |
| :---: |
| ![Portrait Hub](media/layout_portrait.png) |

### 3. XR 최적화 테마 11종 (6 Dark + 5 Light)
반투명 AR 광학 환경과 밝은 환경 모두에서 눈이 편안하도록 11가지 색상 조합 제공:
- **다크 모드 6종 (순수 아몰레드 블랙 `#000000` 베이스)**: 아몰레드 블랙 · 퓨어 모노크롬 · 노르딕 블루 슬레이트 · 세이지 포레스트 나이트 · 웜 에스프레소 차콜 · 트와일라잇 플럼
- **라이트 모드 5종**: 파스텔 미스트 · 웜 샌드 페이퍼 · 소프트 라벤더 · 민트 브리즈 · 피치 블로썸 로즈

| 10종 테마 선택 (Theme Picker) | 라이트 테마 예시 (Warm Sand Paper) |
| :---: | :---: |
| ![Themes Picker](media/themes_picker.png) | ![Light Theme](media/hub_light.png) |

### 4. 앱별 고급 관리 & 입력키 관리 탭 (6 Dedicated Management Tabs)
- **창 관리 (`Windows`)**: 앱별 창 크기 자동 저장·복원, 접근성 기반 빠른 리사이즈, 강제 리사이즈(Force Resizable) 지원
- **다크모드 관리 (`Dark Mode`)**: 앱별 강제 다크모드(`debug.hwui.force_dark`) 자동 전환
- **멀티 사운드 (`Multi Sound`)**: `TAKE_AUDIO_FOCUS` 제어로 여러 앱 소리 동시 재생
- **앱 옵션 (`App Options / AppOps`)**: 앱별 권한/동작(배터리 최적화 제외, 앱 일시중지/동결 등) 상세 설명과 안전한 초기화
- **액티비티 런처 (`Activity Launcher`)**: 앱 내부 숨겨진 화면(Activity) 검색·즐겨찾기·바로 실행
- **입력키 관리 (`Key Manager`)**: 전체 ↔ 앱별 프로파일(상속/덮어쓰기), 버튼 일괄 등록, 4모드 단일키(`짧게/더블/트리플/길게`) & 2키 콤보, 표준 104키 영문/두벌식 가상 키보드, 가상 마우스 & 컨트롤러 자이로 에어마우스, XR 카메라 전용 액션 4종
- **JSON 백업 / 복구**: 허브 포함 7개 탭 전체 또는 항목별 백업 · **불러오기 시 원하는 탭만 선택 적용 가능** (미설치 앱 설정도 보존 후 추후 설치 시 자동 반영)

| 창 크기 관리 (Window Size) | 앱 옵션 (App Options) | 액티비티 런처 (Activities) |
| :---: | :---: | :---: |
| ![Window Size](media/tab_window_size.png) | ![App Options](media/tab_app_options.png) | ![Activities](media/tab_activities.png) |

---

## 📥 설치 및 초기 설정 / Installation & Setup

### 사전 준비 (Requirements)
1. **Android XR (XREAL Aura)** 또는 Android 13+ (API 33+) 기기
2. **Shizuku** 설치 및 무선 디버깅으로 서비스 시작
   - 🌐 공식 홈페이지: https://shizuku.rikka.app/
   - 📱 Google Play 다운로드: https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api

### 설치 순서 (Quick Start)
1. **[AuraWindowManager-v1.0.12.apk 바로 다운로드 (3.94 MB)](https://github.com/ppej1/AuraWindowManager-Release/releases/latest/download/AuraWindowManager-v1.0.12.apk)** 후 설치 *([전체 릴리즈 목록 보기](https://github.com/ppej1/AuraWindowManager-Release/releases))*
2. 앱 실행 시 나타나는 **초기 필수 설정** 3단계 완료:
   - **1) Shizuku 권한 승인** (`권한 요청` → `항상 허용`)
   - **2) 배터리 최적화 해제** (`제한 없음`)
   - **3) 미사용 시 앱 활동 일시중지 끄기**
3. 3가지가 모두 완료되면 다음 실행부터는 설정 화면 없이 바로 허브로 진입합니다.

---

## 📋 최근 업데이트 내역 / Changelog

### v1.0.12
- **[수정] 자동 화면 재정렬 전 경로 제어 보강**
  - 앱 실행 · 창 전환 · 슬롯 앱 교체 · 포커스 복귀 · 개별/일괄 크기 변경 · 묶음 실행 · 개별/전체 앱 종료까지 모든 자동 재정렬 경로에 실시간 토글 게이트를 적용했습니다.
  - 자동 화면 재정렬이 **OFF** 상태일 때는 기존 창 배치를 그대로 유지하며, 수동 `화면 재정렬` 버튼 및 이동 모드 자이로 자동 재정렬은 독립적으로 정상 동작합니다.
- **[추가] 빠른 설정 `화면 재정렬` 롱프레스 토글**
  - 빠른 설정(및 `전체 빠른 설정` 팝업)의 `화면 재정렬` 타일을 **짧게 누르면** 기존 수동 `화면 재정렬`을 실행하고, **꾹 누르면(롱프레스)** 자동 화면 재정렬 ON/OFF를 즉시 전환합니다(햅틱 · 한/영/일 안내 피드백 및 설정/백업 동기화).

### v1.0.11
- **[추가] 7번째 탭 `입력키 관리 (Key Manager)` v2 정식 도입**
  - **전체 ↔ 앱별 프로파일 계층 구조 (`앱 프로파일 > 전체 프로파일`)**: 앱에서 `기본` 그룹은 자동 상속(ON), 비기본 전역 그룹은 기본 OFF 및 접힘 상태로 시작하며 그룹 헤더 전체 토글·개별 토글·앱 전용 덮어쓰기(`이 앱만 편집`)를 지원합니다.
  - **버튼 일괄 등록 & 그룹 전체 삭제**: 컨트롤러/리모컨 버튼을 연속 입력하면 블루투스/입력 기기 이름으로 새 그룹을 자동 생성해 중복 없이 `아무것도 안 함(NO_OP)` + `원본 키 차단 ON`으로 일괄 등록합니다. 그룹 삭제 시 소속 매핑과 앱 상속 참조까지 함께 완전 삭제됩니다.
  - **4모드 단일 키 & 2키 동시 입력(콤보) 안정화**: `짧게 누름` / `더블탭` / `트리플탭` / `길게 누름`을 한 버튼에서 동시에 지원하며, 2키 콤보 입력 시 단일 키가 함께 실행되지 않도록 `110ms` 유예 창·`280ms` 억제·고착 키 방지를 적용했습니다. (기존 등록 버튼도 `원본 키 차단 ON` 자동 적용)
  - **표준 104키 가상 키보드 · 물리 키 입력 대기 · 마우스 & 컨트롤러 자이로 에어마우스**: 영문 QWERTY + 한글 두벌식, `Ctrl`/`Alt`/`Shift`/`Win` 조합키, 가상 마우스 클릭/휠/커서 이동, Android 12+ 외부 컨트롤러 자이로 에어마우스(실시간 장치 감지·민감도·축 반전)를 지원합니다.
  - **XR 카메라 전용 액션 4종 & 절전 키**: `XR 카메라 촬영/녹화 토글`, `사진 모드 전환`, `동영상 모드 전환`, `안전 종료`(녹화 저장 후 안전 종료, 자체 키 재가로채기 방지), `Sleep` / `Awake` / `Sleep·Awake 토글` 액션을 추가했습니다.
  - **앱 선택 UI 4열 아이콘 그리드 통일 & 백업 지원**: 프로파일 추가·액션 앱/묶음·조건부 허용/제외·미디어 제어 대상 앱 선택창 전체를 `일반/시스템/백그라운드/전체` 분류 탭 + 4열 앱 아이콘 그리드로 통일하고 `입력키 관리` 전용 JSON 백업/복원을 추가했습니다.
  - **참고**: XREAL Aura의 **`안경 홈키(314) + 안경 조광키(313)`**는 OS 내장 스크린샷 단축키이므로, 키 매퍼에서 해당 콤보는 액션을 `아무것도 안 함(NO_OP)` + `원본 키 차단 ON`으로 두면 중복 저장·깨짐 없이 OS가 1장만 정상 촬영합니다.

### v1.0.10
- **[추가] 빠른 설정 게이지 바 3종 (안경 조광 0~4단계 · 화면 밝기 · 미디어 음량) & 2D 컨트롤 센터 그리드**
  - 가로(`2×1`) / 세로(`1×2`) 크기를 지원하며, 세로 게이지 옆에 1×1 일반 버튼 2개가 빈 공간 없이 자동 배치됩니다.
  - **게이지 조작 방식 구분**:
    - **게이지 바 안쪽 (탭 · 드래그)**: 좌우(가로 모드) 또는 상하(세로 모드)로 값만 즉시 조절 (타일 이동·설정창 간섭 없음)
    - **아이콘 짧게 탭**: `0 ↔ 100%` 즉시 토글 (조광 `0↔4단계`, 밝기 `1%↔100%`, 음량 `음소거↔해제`)
    - **바깥 프레임 · 아이콘 길게 누르기 (제자리)**: 가로/세로 방향 전환 및 OS 설정 이동 팝업
    - **바깥 프레임 · 아이콘 길게 눌러 이동**: 빠른 설정 타일 위치 드래그 재배치
  - **레이아웃별 배치 개별 저장**: 세로·가로·일반·대형 모드마다 빠른 설정 순서와 게이지 가로/세로 방향을 독립 저장합니다.
- **[추가] 이동 모드 자동 화면 재정렬**: 빠른 설정 `[이동 모드]` 타일을 길게 눌러 활성화 및 각도(`Y: 5~180°` 기본 `25°`, `P: 5~90°` 기본 `20°`)·반응 시간(`0.01~5.00초` 기본 `0.01초`)을 설정할 수 있습니다. 사람마다 고개를 돌리는 각도와 사용 환경이 다르므로 `[이동 모드]`를 길게 눌러 자신에게 맞는 각도를 조정해 사용하세요. 이동 모드가 켜져 있고 표시 중인 앱이 있을 때만 백그라운드에서 동작합니다.
- **[추가] 빠른 설정 OS 스타일 길게 누르기**: Wi-Fi, 블루투스, 비행기 모드, 방해 금지, 위치, 자동 회전, 다크/야간 모드, 화면 전송, 마이크, 접근성 등의 타일을 길게 누르면 해당 OS 설정 화면으로 바로 이동합니다.
- **[추가] 시스템 정보 보드 XR/글래스·퍽 센서 7종**: 글래스 NTC 온도 · 조도 · 착용 감지 · 회전 각도(`Y/P`) · 팬 RPM · 퍽 기울기 · XR FPS 보드 타일을 추가했습니다.
- **[추가] 앱 목록 · 즐겨찾기 · 실행 중인 앱 편의성 강화**:
  - 전체 앱 목록에서 앱을 길게 누르면 **앱 정보 / 앱 삭제** 팝업이 표시됩니다.
  - 메인 화면 즐겨찾기에서 앱을 길게 눌러 드래그하면 `[+ 앱 추가]` 버튼이 `[여기에 놓아 제외]`로 바뀌어 바로 제외할 수 있습니다.
  - 실행 중인 앱 카드에 **앱별 음소거(`🔇`)** 버튼을 추가하고, 전 모드에서 제어 버튼(`교체 · #순위 · ▲/▼ · 🔇 · 🔒 · 크기 · ×`)을 우측 정렬로 통일했습니다.
  - 탭 이름을 `창 크기`에서 `창 관리`로 변경했습니다.
- **[개선] AR 광학 환경 맞춤 테마**: 다크 테마 6종 전체의 배경을 순수 아몰레드 블랙(`#000000`) 기반으로 통일해 반투명 XR 시야 투과성을 높였으며, 라이트 테마 5종은 기존 밝은 배경을 유지합니다.

### v1.0.9
- **[수정]** APK 설치 후 초기 설정에서 접근성 서비스를 등록할 때 Android의 제한된 설정 권한으로 실패할 수 있던 문제를 보완. Shizuku로 권한을 허용하고 등록 여부를 확인하며, 기존 접근성 서비스는 보존
- **[추가]** 빠른 설정 편집에서 앱의 액티비티를 찾아 사용자 이름과 아이콘을 지정한 타일로 등록 가능

### v1.0.8
- **[추가]** 실행 중인 앱 조합 저장 시 Aura Window Manager 포함 여부 선택; 포함하면 현재 포커스 순위·창 크기·보호(🔒) 상태를 저장하고 묶음 실행 시 복원

### v1.0.7
- **[수정]** 허브 주기 갱신 중 반복되던 SystemUI 빠른 설정 타일 `dumpsys`를 제거해 XR 창 움찔 현상 해결
- **[개선]** 허브 데이터·실행 앱 상태는 전면에서 3초 간격 갱신, 백그라운드에서는 중지하며 중복 갱신 방지
- **[개선]** 시계 표시 1초 갱신 유지; 빠른 설정 타일 전체 상태는 진입 시와 Aura 내 타일 조작 후 동기화

### v1.0.6
- **[추가]** 실행 중인 앱 카드에서 앱 교체, 포커스 순위와 보호 상태 승계; 교체한 슬롯에 새 앱을 배치하고 역순 포커스 전환 후 화면 재정렬
- **[수정]** 앱 실행·종료·교체 및 화면 재정렬 타일의 포커스 순서 안정화; Aura가 다른 앱에 자리를 양보한 뒤 알림에서 복귀하면 원래 슬롯 복원
- **[수정]** 묶음 저장 시 현재 포커스 순서와 보호 상태 저장, 묶음 실행 시 보호 상태 적용; 실행 목록에 없는 유령 보호 패키지 정리
- **[추가]** 빠른 설정에 모든 창 내리기(홈) 추가; 바닥 타일을 언어별 이름으로 탐색하고 없으면 XR 환경 설정으로 폴백
- **[수정]** 접근성 서비스 자동 복구 시 다른 앱의 기존 접근성 서비스를 보존
- **[개선]** 세로·가로·일반·대형 UI 반응형 배치, 실행 앱 카드와 빠른 설정 레이아웃 조정; 포커스 교체 아이콘 및 두 줄 카드 표시

### v1.0.5
- **[추가]** OS 수준 무재시작 포커스 전환 (`ActivityTaskManager.moveTaskToFront`) — PC 커넥트·넷플릭스 등 포커스 전환 시 연결/재생 끊김 해소
- **[추가]** 실행 중인 앱 보호 우선순위 (`#1~#4` · `▲`/`▼`) 및 4개 초과 시 기존 4순위 자동 해제
- **[추가]** 무중단 허브 열기 (`Aura Hub` XR 빠른 설정 타일 / 상단 알림바 `허브 열기 (보호 유지)`) 및 아우라 종료 시 밀려난 앱 자동 복원 (`4-2` 설정 토글)
- **[추가]** 묶음 실행 최대 **5개** 확장 · 실행 중인 앱 조합(순서·크기·보호 우선순위) 바로 묶음 저장/기존 묶음 갱신 · 묶음 복사 · 편집 화면 **1:1 앱 교체**(크기/순서/보호 승계)
- **[추가]** 화면 크기 프리셋 **24종 + 사용자 커스텀 등록** · 2축 필터(`전체`/`⭐ 즐겨찾기`/`포트레이트·스퀘어·와이드·파노라마` × `소·중·대`) · 기본 카테고리 저장 · 21:9/32:9 파노라마 및 세로+ 프리셋 7종
- **[추가]** JSON 백업 불러오기 시 6개 탭 중 원하는 항목만 선택 복구
- **[수정]** 5창 상태에서 5번째 앱 실행 시 간헐적 미실행 문제(Chrome·PC 커넥트 등) 및 묶음 실행 시 "기존 열려 있는 앱 닫고 열기" 기본값 OFF 변경
- **[수정]** 신규 설치 앱 실시간 반영, 삼성 인터넷 등 즐겨찾기 목록 누락 수정, 가로모드 실행 중인 앱 카드 컴팩트화 및 3개 액션 버튼 1줄 고정

---

## ⚠️ 사용 시 주의사항 / Notes

- **이동 모드 자동 재정렬 안전 및 면책 안내 (Safety & Disclaimer)**:
  - 이동 모드 자동 재정렬 기능은 정차·착석 또는 안전한 실내 환경에서의 시야 편의를 위한 보조 기능입니다.
  - **운전, 자전거·전동 킥보드 주행, 보행 중 시야가 방해될 수 있는 위험 환경에서는 절대 사용하지 마세요.**
  - 본 앱은 현 상태 그대로(AS-IS) 제공되며, 부주의한 사용으로 발생하는 사고나 손해에 대한 책임은 사용자 본인에게 있습니다.
  - *Travel Mode auto-recenter is intended only for seated or safe indoor use. Never use while driving, cycling, or walking in hazardous environments. Provided AS-IS at your own risk.*
- **5창 제한 동작 안내 (Android XR OS 구조)**:
  - 이미 5개 앱이 열려 있을 때 **XR 기본 앱 아이콘으로 Aura를 열면**, OS 정책상 Aura 창이 먼저 생성되면서 **보호 4순위 앱이 한 번 최소화됐다가 복구**됩니다.
  - **상단 알림창(`허브 열기 (보호 유지)`)** 또는 **XR 빠른 설정의 `Aura Hub` 타일**로 열면, Aura에서 마지막으로 연 비보호 앱이 먼저 닫히고 **보호 중인 4개 앱이 최소화·끊김 없이 유지**됩니다. (이후 Aura를 닫으면 닫혔던 앱이 자동으로 다시 열립니다.)
- **권한 안내**: Shizuku 권한 및 접근성 서비스를 사용하며, 창 크기를 수동으로 조절하면 자동으로 기록·복원됩니다.

---

## 🔒 개인정보 및 네트워크 / Privacy
- **100% 오프라인 동작**: 인터넷 권한이나 외부 서버 전송, 광고, 분석 SDK가 전혀 없습니다.
- 모든 설정과 백업 파일은 사용자의 기기 내부에만 저장됩니다.
- 소스코드는 비공개로 관리되며, 본 레포지토리는 공식 서명된 Release APK 배포 및 문서 제공 전용입니다.

---

## 📜 오픈소스 라이선스 고지 / Open Source Licenses

본 앱은 아래 오픈소스 라이브러리를 사용합니다. 전문은 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)에서 확인할 수 있습니다.
- **Shizuku API & Provider** (`dev.rikka.shizuku:api`, `provider`) — MIT License ([공식 사이트](https://shizuku.rikka.app/) · [Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api))
- **AndroidX / Jetpack Compose / Material 3** — Apache License 2.0
- **Kotlin Standard Library / Coroutines / Serialization** — Apache License 2.0
