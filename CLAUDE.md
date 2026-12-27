# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소에서 작업할 때 참고하는 안내서입니다.

## 언어

사용자에게 항상 한국어로 답합니다.

## 개요

혼자 떠나는 일본 3박 4일 여행을 위한 개인용 여행 플래너입니다(일정 초안: 오사카·교토). 앱 전체가 `travel-plan.html` 파일 하나이며, CSS와 바닐라 JS가 파일 안에 함께 들어 있습니다. 의존성, 빌드 단계, 린터, 테스트, git 저장소는 없습니다. 화면 문구는 한국어입니다.

## 실행

브라우저에서 파일을 바로 엽니다: `Start-Process .\travel-plan.html`

브라우저 창을 띄우지 않고 레이아웃 변경을 확인하려면 헤드리스 Chrome을 사용합니다(`--screenshot`에는 절대 경로가 필요합니다).

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --user-data-dir="$env:TEMP\tp-prof" --window-size=1000,1300 --screenshot="$env:TEMP\shot.png" "file:///c:/jjkimAI/travel-plan.html"
```

## 구조

- **상태:** 하나의 `data` 객체(`title`, `start`, `rate`, `days[].items[]`, `budget[]`, `packing[]`, `places[]`)를 `localStorage`의 `KEY`에서 불러오고, 저장된 값이 없으면 `initial`의 복사본을 사용합니다.
- **저장된 데이터가 `initial` 변경을 가림:** 페이지는 처음 열릴 때 바로 저장됩니다. 그래서 이미 페이지를 연 적이 있는 브라우저에서는 이후 `initial`을 수정해도 보이지 않으며, 사용자가 "처음 상태로"를 눌러야 반영됩니다. 이때 사용자가 수정한 내용은 지워집니다. `KEY`를 바꿔도 저장된 수정 내용을 더 이상 불러오지 않습니다. `data`의 형태를 바꿀 때는 저장된 데이터를 새 형태로 변환해야 합니다.
- **렌더링:** 탭마다 `draw*` 함수가 있고, `replaceChildren`으로 해당 섹션을 다시 만듭니다. 입력란에 글자를 입력하면 다시 그리지 않고 `data`만 바꿔 저장하므로 입력 포커스가 유지됩니다. 행을 추가하거나 삭제하면 다시 그립니다. 합계나 개수 같은 계산 값은 각 함수 안의 `update()`가 갱신합니다.
- **DOM 헬퍼:** 요소는 `el`, `field`, `choice`, `del`, `add`, `map`으로 만듭니다. 사용자가 입력한 텍스트는 `value`, `textContent` 같은 속성으로만 넣고 `innerHTML`은 사용하지 않습니다.
- **행 레이아웃:** 행 종류마다 별도의 CSS 그리드(`.sched`, `.bud`, `.pack`, `.place`)가 있습니다. 열을 바꿀 때는 기본 규칙과 `max-width:640px` 재정의(있는 경우)를 함께 수정합니다. 시간 열은 약 150px이 필요합니다. 120px에서는 한국어 시간 표시("오후 12:00")가 잘립니다.
- **고정된 여행 기간:** "3박 4일 · 혼자" 문구와 종료일(`dateOf(3)`)은 `data.days`에서 계산하지 않고 `drawRange`와 헤더 마크업에 직접 적혀 있습니다.

`initial`의 예산 금액과 환율은 조사한 가격이 아니라 예시 값입니다.
