# 앱별 서비스 이용약관

[약관 목록](index.html)에서 앱을 선택하세요. 아래 링크는 저장소의 파일이며 실제 공개본과 반영 시점이 다를 수 있습니다.

| 앱 | 약관에서 확인할 사항 |
| --- | --- |
| [퀴즈 앱](quiz/index.html) | 계정 이용과 회원 탈퇴, 구매·환불 |
| [배워언어](learn-lang/index.html) | 기기 기록과 수동 백업, 계정 삭제 범위 |
| [라펀다스](lafundas/index.html) | 기기 내 학습 기록과 초기화, 스토어 이용 |

## 배워언어의 계정과 기록 관리

Google 비밀번호는 Google에서 관리합니다. 지원 버전의 **설정 → Google 계정 백업·복원**에서 서버 백업만 삭제하거나 본인 확인 후 앱 계정까지 삭제할 수 있습니다. 기기 기록과 Google 계정 자체는 유지됩니다. 별도로 복사한 백업은 직접 관리하세요.

## 파일 구성

- `index.html`: 약관 목록
- `quiz/index.html`: 내가 쓰려고 만든 퀴즈 앱 서비스 이용약관 (운영자 하진욱, 문의 nukabyte@gmail.com)
- `.nojekyll`: GitHub Pages에서 정적 파일 그대로 게시
- `todo_logs/`: 작성·검증·변경 기록
- `AGENTS.md`: 후속 변경 시 작업 지침

## 현재 상태

별도의 설치나 API 키가 필요 없는 정적 HTML입니다. GitHub Pages에 게시하기 전에 기존 공개본, 서비스 운영자와 시행일을 확인하세요. 로컬에서 작성한 개정안이 공개됐다고 가정하지 않습니다.

## 미리보기

`quiz/index.html`을 브라우저에서 직접 열거나 이 폴더에서 `python -m http.server 18090 --bind 127.0.0.1`을 실행한 뒤 `http://localhost:18090/quiz/`에 접속합니다. 인증·외부 스크립트·쿠키를 사용하지 않습니다.

## GitHub Pages 게시

1. 저장소의 Git 원격과 게시 브랜치, 현재 Pages 설정을 확인합니다. 기존 연결을 유지하고 별도 요청이 있을 때만 게시합니다.
2. 게시 대상 전체 변경을 검토합니다. 승인된 범위에서만 원격을 갱신하며 기존 이력을 강제로 바꾸지 않습니다.
3. 최초 설정이 필요한 경우에만 별도 승인 후 저장소 Settings → Pages에서 `Deploy from a branch`, `main`, `/(root)`를 선택합니다. 계정의 Pages 이용 조건과 저장소 공개 범위를 확인합니다.
4. 배포 완료 후 아래 예상 URL이 로그인 없이 열리는지, 모바일 화면·개인정보처리방침 연결이 정상인지 확인합니다.
5. 공개 약관 내용과 Play Console에 입력한 운영자/연락처/상품 설명을 대조하고 앱별 서비스 약관 URL에 등록합니다.

**앱별 약관 주소**
- 목록: https://brokenmental.github.io/terms-of-service/
- 퀴즈 앱: https://brokenmental.github.io/terms-of-service/quiz/
- 배워언어: https://brokenmental.github.io/terms-of-service/learn-lang/
- 라펀다스: https://brokenmental.github.io/terms-of-service/lafundas/

기존 개인정보처리방침은 https://brokenmental.github.io/privacy-policy/quiz/ 이며 이용약관과 별도입니다.

## 공개 전 확인

- 운영자 하진욱 및 이메일은 사용자 확인/기존 앱 정보를 반영했습니다. 판매자에 요구되는 전화번호·주소 등은 Play Console에서 별도로 확인해야 하며 이 페이지에 임의 추가하지 않았습니다.
- 약관 시행일은 2026-11-09로 작성했습니다. 실제 게시·고지 시점이 달라지면 시행일을 맞추고 앱 공지 등 필요한 고지를 진행합니다.
- 실제 판매 상품의 종류·기간·복구·환불 조건은 구매 화면 및 운영 정책과 일치해야 합니다. 정기 결제는 제공되는 경우에만 해당 조항이 적용됩니다.
- 약관에 기재한 이의제기·문의·공지·유료 이용 권리 보호 절차를 실제로 이행해야 합니다. 앱 내 약관 링크/동의 UI를 새로 구현한 것은 아닙니다.
- 현재 기능을 반영한 운영자 검토용 초안이며 법률 검토나 모든 배포 국가의 준수 여부가 보장된 문서는 아닙니다. 포괄적 환불 거절·고의/중과실 면책·강행적 소비자 권리 배제는 넣지 않았습니다.
- 개인정보처리방침의 최신성·광고/AI 처리 공개 범위 및 실제 배포 국가 등은 별도 점검 대상입니다. 기존 정책 문서를 이번에 자동으로 수정하지 않았습니다.

## 참고 자료

- Google Play 판매자 상태·앱별 약관: https://support.google.com/googleplay/android-developer/answer/17594752?hl=ko
- Google Play 환불 정책: https://support.google.com/googleplay/answer/2479637?hl=ko

게시·약관 내용 변경 시 `todo_logs/todo_log_YYYY-MM-DD.md`에 적용일과 검증 결과를 기록합니다. 계정 비밀번호, API 키, 주문 원본이나 이용자 기록은 이 저장소에 보관하지 않습니다.

<details>
<summary>최초 추가 당시의 준비 기록</summary>

## 배워언어 추가 (2026-11-09)

- `learn-lang/index.html`: 배워언어 서비스 이용약관. 로컬 영어·일본어 학습, 포인트 상점, 기록/백업, TTS/학습 알림, 콘텐츠·이용자 권리를 반영했다.
- `learn-lang/seller-status.md`: 운영자용 판매자 상태 확인·게시 준비 기록. 실제 판매자 선언은 미확인이며 무료 앱만을 이유로 비판매자로 단정하지 않았다.
- 운영자/이메일은 기존 quiz의 사용자 확인 정보 및 배워언어의 기존 문의 이메일을 기준으로 반영했다. 법적 제공자 일치 여부와 시행일은 게시 전 운영자 확인 대상이며 HTML에 임의 시행일을 넣지 않았다.
- 예상 주소: https://brokenmental.github.io/terms-of-service/learn-lang/ — 이번 변경은 로컬 파일 작성이며 push·Pages 게시·콘솔 등록은 하지 않았다.
- 기존 배워언어 개인정보처리방침에는 현재 미제공 마이크/STT 설명이 남아 있다. 별도 개인정보 저장소는 미수정이며 게시 전 실제 처리와의 정합성 확인이 필요하다.
- 검증: 목록/배워언어 HTML 구조·UTF-8·모바일 viewport·목차와 로컬 링크·외부 스크립트 부재, 임시 로컬 HTTP의 `/`·`/learn-lang/` 응답 및 한글 확인. 시각적 브라우저 검수·법률 검토·공개 URL 검증은 별도다.

## 라펀다스 추가 (2026-11-18)

- `lafundas/index.html`: 성장 대화·3언어 학습·만화·TTS·저장 표현, 기기 내 기록·초기화, 광고·보상, 광고 제거 구매/복원·환불과 이용자 권리를 반영한 11개 조항.
- 기존 라펀다스 개인정보처리방침과 앱 코드의 운영자 하진욱·문의 nukabyte@gmail.com 및 실제 기능을 기준으로 작성했다. 기존 별도 이용약관 원문은 확인되지 않았다.
- 시행일과 판매자 전화번호·주소는 임의로 정하지 않았다. 실제 시행일·고지 방법·판매자 공개 정보 및 각 스토어의 상품 안내는 운영자가 확인한다. 현재 앱에 약관 동의나 링크 UI를 추가한 작업은 아니다.
- 공개 URL: https://brokenmental.github.io/terms-of-service/lafundas/ (push 후 공개 응답 별도 검증).
- 개인정보처리방침: https://brokenmental.github.io/privacy-policy/lafundas/
- Google Play 판매자 안내와 환불 정책을 확인했다. 법적 권리 일괄 배제나 임의 환불 기한을 두지 않았다. 법률 검토·실제 구매/환불 실증은 별도다.
- 검증: HTML 구조·UTF-8·viewport·목차/상대 링크 및 임시 HTTP200/한글 응답 확인. 브라우저 시각 검수는 미수행.

</details>

## 배워언어 수동 백업과 계정 종료 약관 개정

[배워언어 약관 1.1](learn-lang/index.html)은 2026년 12월 31일 공지하고 같은 날 23시 59분(한국시간)부터 시행합니다. 그 전까지는 [약관 1.0](learn-lang/previous-2026-12-31.html)이 적용됩니다. 선택형 백업, 복원과 이용 종료를 설명하며 로그인 없이 학습할 수 있습니다.

[변경과 검증 기록](todo_logs/todo_log_2026-12-31.md#배워언어-수동-백업과-계정-종료-약관-개정)

## 반복 실행과 디스크 사용량

1. 개발 전과 검증 직전에 저장소 전체와 `learn-lang/`의 파일 수와 바이트 합계를 기록한다. 숨김 파일을 포함하고 `.git`과 링크는 제외한다. 공유 캐시와 가상 디스크는 별도로 표시한다.
2. 저장소 루트에서 `Get-ChildItem -Path */index.html -File | ForEach-Object { $html = Get-Content -LiteralPath $_.FullName -Raw -Encoding utf8; if ($html -notmatch '<title>' -or $html -notmatch 'viewport' -or $html -notmatch '</html>') { throw $_.Name }; $_.Directory.Name }` 명령을 같은 조건으로 두 번 실행한다. 각 실행 후 같은 범위를 측정하고 새 경로가 계속 생기는지 확인한다. 다른 작업이 파일을 생성한다면 해당 출력도 따로 측정한다.
3. 모든 앱의 `index.html`을 검사한다. 시행일별 약관과 공개 URL은 유지한다. 정리 전후 수치와 보존 이유, 재검증 결과는 날짜별 작업 로그에 남긴다.
