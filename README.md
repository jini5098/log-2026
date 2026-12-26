# LOG 2026 — @jini5098의 GitHub 연말정산

2026.05.16 → 2026.12.26. `@jini5098`(+ `riplune` 조직 1개)이 공개한 GitHub 기록만 모아 만든 단일 파일 연말정산 사이트입니다.
외부 라이브러리·백엔드·fetch 없이 `index.html` 하나로 동작해요 (file:// 로도 열려요. 글꼴만 CDN을 쓰고, 오프라인이면 시스템 글꼴로 떨어져요).

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 사이트 전체 (CSS·JS·데이터 인라인 포함, 약 170KB) |
| `repo-stats.json` | 같은 데이터의 백업/원본 (나중에 숫자를 갱신할 때 편한 형태) |
| `og-cover.png` | SNS 미리보기(OG) 이미지 — 히어로 화면 캡처 (1280×800) |
| `README.md` | 이 문서 |

작성 원본(빌드 조각)과 검증 스크립트는 `work/log-2026/`에 있어요.

## 담긴 숫자 (2026-12-26 KST 수집, GitHub REST API)

- 공개 저장소 **33개** — jini5098 32 + riplune 1
  - 라이브 사이트(HTTP 200 확인) **28곳** — jini5098 27(하위 26 + 허브) + riplune 1
  - 도구·프로필(웹 페이지 없음) **5개** — chat, Entry-Layer-Folders, jini5098(프로필 README), TED-BigData, vitreo-island
  - 종료 안내만 남은 라이브 페이지 2곳: `-`(플레이존, 12-23) · `class.github.io`(우리반 광장, 12-09)
- 누적 커밋 **623개** (33개 저장소 기본 브랜치, 자동 데이터 갱신 커밋 포함) · 활동한 날 **58일** · 활동 개월 **8개월**(5~12월)
- 가장 뜨거운 달 **12월** (468커밋, 전체의 75.1%) · 가장 바쁜 하루 **12.20** (58커밋, 새 저장소 2개: Vitreo Island·GOLDEN FELT)
- 연속 커밋 **19일** (12.08~12.26) · PWA 매니페스트 12곳 · 전체 코드 용량 8.70MB
- 첫 저장소 `LOG` 2026-05-16 10:18 KST · 마지막 커밋 2026-12-26 16:53 KST(`with`)

## 데이터와 원칙

- 공개 저장소에서 확인되는 사실만 사용합니다. 전화번호·이메일·주소·비공개 계정·API 키 등은 넣지 않았어요.
- 각 사이트의 한 줄 소개와 이야기는 실제 라이브 페이지의 제목·설명, README, 저장소 설명을 보고 쓴 것입니다.
- 카테고리 6갈래(게임·아케이드 8 / AI·실험 3 / 타이포·창작 4 / 일상·유틸 8 / 학교·커뮤니티 6 / 인프라·도구 4)는 이 페이지를 위해 묶은 것입니다.

## 숫자를 갱신하려면

1. `work/log-2026/build_data.py`의 입력(`tmp/jini-repos.json`, `tmp/riplune-repos.json`, `tmp/commits/`, `tmp/languages.json`)을 새로 받고
2. `python3 work/log-2026/build_data.py && python3 work/log-2026/build.py`

## 로컬에서 열기

`index.html`을 브라우저로 바로 열거나, 폴더에서 `python3 -m http.server 8000` 후 `http://localhost:8000/`으로 열면 됩니다.
라이브: https://jini5098.github.io/log-2026/ · 저장소: https://github.com/jini5098/log-2026
