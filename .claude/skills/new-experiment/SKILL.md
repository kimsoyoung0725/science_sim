---
name: new-experiment
description: 과학 실험 주제를 받아 researcher, builder, verifier 서브에이전트로 시뮬레이션 HTML을 만들고 주제별 폴더에 저장한 뒤 GitHub에 올린다. "/new-experiment 주제" 또는 "~ 실험 시뮬레이션 만들어줘" 요청에 사용.
---
# 새 실험 시뮬레이션 만들기

입력: 실험 주제 (예: "빛의 굴절", "물질의 상태 변화")

## 1. 준비
- 주제를 영문 소문자와 하이픈으로 된 slug로 바꾼다. 예: 빛의 굴절 → `light-refraction`
- `experiments/<slug>/` 가 이미 있으면 덮어쓰지 말고 사용자에게 새로 만들지, 고칠지 묻는다.
- 폴더를 만든다.

## 화면 규격
모든 새 실험은 CLAUDE.md의 "화면 규격"(1366×768, 스크롤 없이 탭으로 정보 분리)을 따른다. 에이전트에게 작업을 넘길 때 이 규칙을 함께 알리고, 기존 실험 폴더는 수정하지 않는다.

## 2. 조사: researcher 에이전트
researcher에게 주제와 폴더 경로를 넘겨 `research.md` 를 만들게 한다.

## 3. 제작: builder 에이전트
builder에게 `research.md` 경로를 넘겨 `index.html` 을 만들게 한다.

## 4. 검증: verifier 에이전트
verifier에게 폴더 경로를 넘겨 `verify.md` 를 만들게 한다.
- `결론: 수정 필요` 이면 verify.md를 builder에게 넘겨 고치게 하고, verifier로 다시 검증한다.
- 이 수정 반복은 최대 2번까지 한다. 그래도 남은 문제는 사용자에게 보고한다.

## 5. 정리와 업로드
- `experiments/list.js` 의 `window.EXPERIMENTS` 배열에 항목을 하나 추가한다. 메인 페이지가 이 목록으로 카드와 검색을 만든다.
  필드: slug, title, unit(교과서 단원명), grade(예: 중2), keywords(검색용 개념어 5~10개), description(한두 문장), added(YYYY-MM-DD)
- 루트 `README.md` 의 "실험 목록" 표에 `| 주제 | 단원 | [열기](experiments/<slug>/index.html) |` 한 줄을 추가한다.
- 그 주제 폴더와 목록 파일만 커밋한다: `git add experiments/<slug> experiments/list.js README.md`
- 커밋 메시지: `실험 추가: <주제>`
- 현재 작업 브랜치로 push 한다.

## 6. 보고
사용자에게 다음을 짧게 알린다: 만든 폴더, 시뮬레이션에서 조작할 수 있는 것, 검증 결과(통과 항목 수와 남은 문제), 데스크톱 스크린샷.
