# 변경 이력

원격 Git 태그가 가리키는 커밋, 버전 사이의 Git 기록과 기존 GitHub 릴리스 설명을 대조해 정리했습니다. 아래 게시 날짜는 GitHub의 UTC 날짜입니다. 과거 항목은 당시 변경 기록이며 현재 동작 설명은 최신 사용 안내를 따릅니다.

## 1.1.9 — 2026-11-13

- 메뉴 막대에 '배터리 충전 최적화 설정…' 메뉴를 추가하여 macOS 배터리 설정으로 즉시 이동할 수 있게 했습니다.
- 제어 창 및 사용 안내에 배터리 과충전 및 부풀림 방지를 위한 '최적화된 배터리 충전(80% 제한)' 권장 안내를 추가했습니다.
- mozzi-papa 저장소 이관 및 배포 경로를 최신화했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.9) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.8...v1.1.9)

## 1.1.8 — 2026-11-05

- 화면 꺼짐 방지 요청의 마지막 조회 시각을 새로고침 버튼 도움말로 옮겼습니다.
- 긴 설명 대신 앱 이름·PID·요청 사유를 목록 맨 위에 표시합니다.
- 세부정보에 시스템 글꼴과 한글 단어 우선 줄바꿈을 적용했습니다. 현재 설정·이전 설정 탭에도 적용됩니다.
- 상세 내용이 바뀌면 목록의 첫 항목부터 표시합니다.
- 60초 조회 목적과 결과의 한계를 하단에 간결하게 안내합니다. 조회 주기와 전원 제어 동작은 유지합니다.

[1.1.8 릴리스 노트](docs/qa/2026-11-05-release-1.1.8/RELEASE_NOTES.md)

## 1.1.7 — 2026-11-05

기준: `v1.1.6`의 `e595f00`부터 `v1.1.7`의 `100886b`까지입니다.

- 화면 자동 꺼짐 진단의 단정적 문구를 수정하고 마지막 조회 시각을 추가했습니다.
- 터미널 설치의 강제 종료를 제거하고 체크섬·번들 검증과 백업·교체·실패 복구를 보강했습니다.
- 시험판·잘못된 업데이트 후보를 제외하고 설치 가능한 정식 버전을 선택합니다.
- 네트워크 종류 오표시와 설치·보안 문서 불일치를 수정했습니다.
- macOS Bash 3.2 호환성을 확인하고 모의 설치 21개 상황과 기존 자체검사를 보강했습니다.
- 로컬 Mac에서 새 앱 설치와 전원 설정 켜기·끄기·복원을 확인했습니다. 실제 화면 자동 꺼짐과 장시간 덮개 동작은 미검증입니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.7) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.6...v1.1.7)

## 1.1.6 — 2026-11-03

- 브랜드 A안 앱 아이콘과 사용 안내 알림창 가독성을 개선했습니다.
- 다운로드 페이지의 브랜드 디자인과 참조 아이콘을 반영했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.6) · [기준 커밋 e595f00](https://github.com/mozzi-papa/mac-remote-lid/commit/e595f0059cc9d05a5d9268b62eaa7e7971c42c02) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.5...v1.1.6)

## 1.1.5 — 2026-11-03

- 화면 꺼짐 방해 요청 표시를 정리하고 중복 요청을 병합했습니다.
- 시스템의 일시적인 화면 끄기 지연 요청을 일반 앱 요청과 구분해 처리했습니다.
- 상태 갱신 시 한 시간 간격으로 업데이트를 확인하도록 연결했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.5) · [기준 커밋 45ebf21](https://github.com/mozzi-papa/mac-remote-lid/commit/45ebf2151ce1148e206905564fa29540f39e1436) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.4...v1.1.5)

## 1.1.4 — 2026-11-03

- 화면 꺼짐 방해·현재 설정·이전 설정 탭을 추가했습니다.
- 상세 정보 스크롤 영역의 테두리와 배경을 개선했습니다.
- SSH 접속 명령어 복사 버튼과 메뉴를 추가했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.4) · [기준 커밋 d69d66e](https://github.com/mozzi-papa/mac-remote-lid/commit/d69d66eccbe8ed79013a9897011e2eee35a29f16) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.3...v1.1.4)

## 1.1.3 — 2026-11-02

- 화면 꺼짐 방해 앱 이름·PID·요청 사유를 창과 메뉴에 표시하고 주기 및 수동 갱신을 제공했습니다.
- 원격 모드가 켜진 상태에서 업데이트 전 복원이 막히는 문제를 수정했습니다.
- 인앱 업데이트에 ZIP 체크섬·번들 검증, 기존 앱 백업과 교체 실패 복구를 추가했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.3) · [기준 커밋 0dea9f1](https://github.com/mozzi-papa/mac-remote-lid/commit/0dea9f193781cd707e195e1ac19a83f479911147) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.2...v1.1.3)

## 1.1.2 — 2026-10-26

- 로그인 시 자동 실행과 활성 IP 주소 복사를 추가했습니다.
- IOKit 전원 알림 이벤트 감지와 GitHub 릴리스 기반 인앱 업데이트를 추가했습니다.
- 터미널 한 줄 설치 스크립트와 웹 설치 안내를 추가했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.2) · [기준 커밋 b5839c6](https://github.com/mozzi-papa/mac-remote-lid/commit/b5839c63c6d485c7343b263ca0208080c890a9bd) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.1...v1.1.2)

## 1.1.1 — 2026-10-26

- 메뉴 막대 도트로 잠자기 방지 켜짐·꺼짐·확인 불가 상태를 구분했습니다.
- SSH 접속 허용 설정으로 이동하는 메뉴와 최초 실행 차단 시 허용 안내를 추가했습니다.
- 다운로드 페이지 게시 및 화면 구성을 개선했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.1) · [기준 커밋 d589f74](https://github.com/mozzi-papa/mac-remote-lid/commit/d589f744f69df34a4d79e615d5857ea66c6decd8) · [이전 버전과 비교](https://github.com/mozzi-papa/mac-remote-lid/compare/v1.1.0...v1.1.1)

## 1.1.0 — 2026-10-26

- 메뉴 막대 원격 모드 토글과 이전 전원 설정 복원을 제공했습니다.
- MacBook 배터리 경고와 배터리가 없는 데스크톱 Mac 분기를 구현했습니다.
- 인증 취소·부분 실패·손상된 복원 기록 처리와 다운로드 페이지를 제공했습니다.

[릴리스](https://github.com/mozzi-papa/mac-remote-lid/releases/tag/v1.1.0) · [기준 커밋 1a078d6](https://github.com/mozzi-papa/mac-remote-lid/commit/1a078d6114e2fd7ecffc77baa32b232ac6402cae)
