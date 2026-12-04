# 🔖 cite-log

[![Release](https://img.shields.io/github/v/release/partrita/cite-log?display_name=tag)](https://github.com/partrita/cite-log/releases)
[![License](https://img.shields.io/github/license/partrita/cite-log.svg)](https://github.com/partrita/cite-log/blob/main/LICENSE)

> **크로스플랫폼 스마트 인용 & 문장 수집기**  
> 마우스 드래그 & 우클릭 한 번으로 웹페이지의 핵심 문장과 메타데이터(URL, 제목, 일시)를 수집하고, 로컬 폴더에 정리하여 논문과 발표자료용 콜라주로 엮어냅니다.

---

## ✨ 핵심 기능

1. **마우스 드래그 & 우클릭 컨텍스트 메뉴 (`cite-log`)**
   - 웹서핑 중 기억하고 싶은 문장을 드래그하고 마우스 우클릭 → `cite-log: 인용 수집하기` 선택
   - 즉시 화면 중앙에 직관적인 팝업(모달)이 열리며 추가 메모와 분류를 입력할 수 있습니다.

2. **자동 메타데이터 수집 & 구조화**
   - 📌 **인용 본문**: 드래그한 원문 텍스트 (수정 및 보완 가능)
   - 🌐 **출처 정보**: 원본 웹페이지 제목, 원본 URL, 사이트명, 저자 정보 자동 추출
   - 🕒 **수집 일시**: 정확한 타임스탬프 (YYYY-MM-DD HH:mm:ss) 기록
   - 💡 **나의 생각 / 메모**: 논문 서론 인용 목적, 세미나 발표 슬라이드 번호 등 자유로운 아이디어 기록
   - 📁 **프로젝트 & 태그**: 연구 주제별 분류(예: `학위논문`, `시장조사`) 및 다중 태그(예: `#인공지능`, `#통계`)

3. **지정된 로컬 폴더에 텍스트 파일 자동 저장 & 3가지 저장 모드**
   - **개별 파일 저장**: `cite-log/YYYYMMDD_HHMMSS_[제목].md`
   - **일간 누적(Daily Log) 저장 ⭐**: 하루 동안 수집한 모든 문장을 `cite-log/YYYY-MM-DD.md` 한 파일에 누적 기록하여 로컬 파일 개수를 95% 이상 절감
   - **프로젝트별 폴더 분기**: `cite-log/[프로젝트명]/...` 하위 폴더 자동 분기
   - 파일 형식 지원: **Markdown (`.md`)**, **일반 텍스트 (`.txt`)**, **JSON (`.json`)**
   - **Obsidian, Logseq, Typora, Notion, VS Code** 등에서 프론트매터(YAML)를 완벽하게 인식합니다.

4. **⚡ 대용량 고속 최적화 엔진 (v1.0.1 신규)**
   - **IndexedDB 기반 저장**: 수만 건의 인용도 브라우저 랙 없이 0.001초 만에 쿼리
   - **대시보드 무한 스크롤 (Virtual Pagination)**: 24개 단위 청크 렌더링으로 수천 건의 데이터도 부드러운 스크롤 유지
   - **디바운스 검색 & 역색인 캐시**: 타이핑 멈춤 감지 및 $O(1)$ 태그/프로젝트 필터링 지원

5. **🎨 논문 & 발표자료를 위한 "콜라주 생성기 (Collage Studio)"**
   - 수집된 인용구들을 체크박스로 다중 선택하여 하나의 통합 문서로 합성
   - **마크다운 개요 형식**: 대주제/프로젝트별로 인용구와 본인의 메모가 구조화되어 바로 초안으로 사용 가능
   - **학술 참고문헌(APA) 형식**: 논문 투고용 인용 목록으로 변환
   - 원클릭 클립보드 복사 및 `.md` 파일 다운로드 지원

6. **강력한 대시보드 & 검색**
   - 실시간 키워드 검색 (인용구, 메모, 출처, URL 등)
   - 프로젝트별, 인기 태그별 필터링
   - 전체 데이터 백업 및 복원 (JSON)
   - **중복 인용 감지**: 같은 페이지에서 같은 문장을 실수로 다시 저장하면 저장 전에 알려줍니다.
   - **최근 프로젝트/태그 바로가기**: 자주 사용하는 분류를 칩으로 선택해 반복 입력을 줄입니다.
   - **저장 직후 실행 취소**: 최근 저장한 인용을 5초 안에 히스토리에서 되돌릴 수 있습니다.

---

## 🚀 설치 방법

`cite-log`는 **Windows, macOS, Linux** 환경의 모든 Chromium 기반 브라우저(Google Chrome, Microsoft Edge, Naver Whale, Brave, Vivaldi 등)에서 간편하게 사용할 수 있습니다.

### 1단계: 프로그램 파일 준비하기

아래 두 가지 방법 중 편한 방법을 선택하세요.

#### 방법 A. 배포용 ZIP 파일 다운로드 (일반 사용자 권장)
1. GitHub 저장소의 [**Releases**](https://github.com/partrita/cite-log/releases) 페이지로 이동합니다.
2. 최신 버전의 `cite-log-vX.Y.Z.zip` 파일을 다운로드합니다.
3. 다운로드한 ZIP 파일의 압축을 원하는 폴더에 풉니다.

#### 방법 B. Git으로 클론 (개발자)
터미널을 열고 아래 명령어를 실행합니다:
```bash
git clone https://github.com/partrita/cite-log.git
```

---

### 2단계: 브라우저에 확장 프로그램 등록하기

1. 사용 중인 브라우저의 확장 프로그램 관리 페이지로 이동합니다:
   - **Google Chrome**: 주소창에 `chrome://extensions` 입력 후 엔터
   - **Microsoft Edge**: 주소창에 `edge://extensions` 입력 후 엔터
   - **Naver Whale**: 주소창에 `whale://extensions` 입력 후 엔터
   - **Brave**: 주소창에 `brave://extensions` 입력 후 엔터

2. 페이지 우측 상단의 **'개발자 모드 (Developer mode)'** 토글 스위치를 켭니다.

3. 상단 좌측에 새로 나타나는 **'압축해제된 확장 프로그램을 로드합니다 (Load unpacked)'** 버튼을 클릭합니다.

4. 폴더 선택 창에서 압축을 푼 폴더(또는 클론한 폴더) 내의 **`manifest.json` 파일이 위치한 `cite-log` 폴더**를 선택합니다.

5. 확장 프로그램 목록에 `cite-log | 스마트 인용 및 문장 수집기`가 등록되면 설치가 완료됩니다! 🎉

---

### 3단계: 설치 후 권장 설정 (편의성 극대화)

1. **브라우저 툴바에 고정하기 (Pin)**
   - 브라우저 우측 상단의 퍼즐 조각 모양(확장 프로그램) 아이콘을 클릭합니다.
   - `cite-log` 옆의 **핀(📌)** 아이콘을 클릭하여 브라우저 상단 툴바에 고정하면 언제든 수집 현황과 대시보드를 바로 열어볼 수 있습니다.

2. **다운로드 자동 저장 확인 (매번 묻지 않기)**
   - 브라우저 설정(Chrome 설정 > 다운로드)에서 **'다운로드 전에 각 파일의 저장 위치 확인'** 옵션이 꺼져 있는지 확인하세요. 이 옵션이 꺼져 있어야 인용 수집 시 창이 뜨지 않고 `cite-log/` 폴더로 즉시 파일이 자동 저장됩니다.

---

### 🔄 최신 버전 업데이트 방법

- **ZIP 파일 사용자**: 새로운 릴리스 ZIP을 다운로드하여 기존 폴더에 덮어쓴 뒤, `chrome://extensions` 페이지에서 `cite-log` 카드의 **'새로고침(🔄)'** 아이콘을 누릅니다.
- **Git 사용자**: 폴더 내에서 `git pull` 실행 후 `chrome://extensions`에서 **'새로고침(🔄)'** 아이콘을 누릅니다.

---

## 📖 사용 가이드

### 1. 문장 수집하기
1. 웹페이지에서 원하는 문장을 마우스로 드래그합니다.
2. 마우스 오른쪽 클릭 후 **`cite-log: 인용 수집하기`**를 클릭합니다.
3. 팝업창에서 메모, 프로젝트, 태그를 입력합니다.
4. **`Ctrl + Enter`** (또는 `저장` 버튼)를 누르면 지정된 로컬 폴더에 파일이 자동 생성되고 저장 알림이 표시됩니다.

### 2. 저장되는 파일 예시 (Markdown)
```markdown
---
title: "Attention Is All You Need"
source: "https://arxiv.org/abs/1706.03762"
date: "2026-09-14 09:15:30"
project: "학위논문"
tags: ["Transformer", "DeepLearning", "Attention"]
---

# Attention Is All You Need

> The dominant sequence transduction models are based on complex recurrent or convolutional neural networks...

### 📝 메모 & 코멘트
논문 2장 관련 연구 트랜스포머 등장 배경에 인용할 것.
```

### 3. 대시보드 & 콜라주 생성기 열기
- 브라우저 상단 확장 프로그램 바에서 `cite-log` 아이콘을 누르고 **`🎨 대시보드 & 콜라주 생성기 열기`**를 누릅니다.
- 원하는 인용들을 선택한 후 상단의 **`선택 항목으로 콜라주 만들기`**를 눌러 논문이나 발표자료의 뼈대를 즉시 완성하세요!

---

## 📂 프로젝트 구조

```
cite-log/
├── manifest.json       # Manifest V3 확장 프로그램 설정
├── background.js       # 백그라운드 서비스 워커 (우클릭 메뉴 등록, 파일 다운로드 처리)
├── content.js          # 웹페이지 인라인 팝업 모달 & 메타데이터 추출
├── content.css         # 모달 및 토스트 알림 스타일
├── popup/              # 브라우저 상단 툴바 팝업
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── dashboard/          # 인용 라이브러리 & 콜라주 워크스페이스
│   ├── dashboard.html
│   ├── dashboard.css
│   └── dashboard.js
├── icons/              # 확장 프로그램 아이콘 (16, 48, 128)
├── CHROMEWEBSTORE.md   # 웹스토어 배포 및 권한 명세서
└── README.md
```

---

## 🏷️ GitHub Actions 자동 릴리스 (Release)

Git 태그를 푸시하면 GitHub Actions가 자동으로 확장 프로그램 배포용 ZIP 파일과 SHA-256 체크섬을 생성하여 GitHub Release에 등록합니다:

```bash
# 새로운 버전 태그 생성 (예: v1.0.0)
git tag v1.0.0

# 원격 저장소로 태그 푸시
git push origin v1.0.0
```

- 트리거 시 `cite-log-v1.0.0.zip` 파일이 자동 빌드되어 Release 에셋으로 첨부됩니다.
- GitHub 저장소의 Actions 탭에서 **'Workflow dispatch'**를 통해 수동으로 태그를 지정하여 릴리스를 생성할 수도 있습니다.

---

## 🔒 개인정보 및 보안
- cite-log는 사용자의 어떠한 데이터도 외부 서버로 전송하지 않습니다.
- 모든 인용구, 메모, 방문 기록은 사용자의 컴퓨터 브라우저 로컬 저장소(`chrome.storage.local`)와 지정된 로컬 폴더에만 안전하게 보관됩니다.
