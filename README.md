# 📋 할 일 관리 앱

순수 Vanilla JS로 구현한 개인 할 일 관리 웹 앱입니다.  
외부 라이브러리 없이 HTML5 / CSS3 / ES6+ 만 사용하며, 단일 `index.html` 파일로 동작합니다.

## 🚀 실행 방법

별도 설치 없이 `index.html`을 브라우저에서 열면 바로 실행됩니다.

```bash
# 클론 후 파일 열기
git clone https://github.com/jongmin10/study-02.git
cd study-02
open index.html        # macOS
start index.html       # Windows
```

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 할 일 추가 | 텍스트 입력 후 버튼 클릭 또는 Enter |
| 카테고리 분류 | 업무 / 개인 / 공부 |
| 완료 체크 | 체크박스 클릭 → 취소선 + 목록 하단 이동 |
| 인라인 편집 | 텍스트 더블클릭 → Enter 저장 / Esc 취소 |
| 카테고리 필터 | 탭 클릭으로 카테고리별 보기 |
| 진행률 표시 | 완료율 바 + 카테고리별 통계 |
| 완료 일괄 삭제 | 완료 항목 한 번에 제거 |
| 데이터 영속성 | localStorage 자동 저장 / 복원 |

## 🏗 아키텍처

단일 파일 내 5개 모듈을 IIFE로 분리합니다.

```
TodoStore         — CRUD + localStorage 영속성
FilterManager     — 필터 상태 관리 + 탭 UI
TodoRenderer      — XSS-safe DOM 렌더링 + 인라인 편집
ProgressCalculator — (예약)
App               — 초기화 + 이벤트 위임 + 모듈 연결
```

### 이벤트 흐름

```
사용자 액션
  └─▶ App (_bindEvents — #js-todo-list 단일 위임 리스너)
        ├─▶ TodoStore.add / toggle / remove / update / clearCompleted
        ├─▶ FilterManager.setFilter
        └─▶ _refresh()
              ├─▶ TodoRenderer.renderList(filtered)
              ├─▶ TodoRenderer.renderProgress(all)
              ├─▶ TodoRenderer.renderStats(all)
              └─▶ FilterManager.updateBadges(all)
```

## 🎨 디자인 시스템

CSS 변수로 전체 색상 팔레트를 관리합니다.

```css
--color-primary:         #2563EB   /* 주요 액션 */
--color-work-accent:     #3B82F6   /* 업무 */
--color-personal-accent: #10B981   /* 개인 */
--color-study-accent:    #F59E0B   /* 공부 */
--color-error:           #EF4444   /* 에러 */
```

## 📱 반응형

| 브레이크포인트 | 변화 |
|--------------|------|
| ≤ 768px | 입력 영역 세로 배치, 버튼 전체 너비 |
| ≤ 480px | 카드 여백 축소, 필터 탭 글자 축소 |

`prefers-reduced-motion` 미디어 쿼리로 애니메이션을 비활성화합니다.

## ♿ 접근성

- 모든 인터랙티브 요소에 `aria-label` 적용
- 필터 탭: `role="tablist"` + `aria-selected`
- 진행률 바: `role="progressbar"` + `aria-valuenow` 실시간 갱신
- 에러 메시지: `role="alert"` + `aria-describedby` 연결
- 전체 키보드 내비게이션 지원 (Tab → Enter)
- `:focus-visible` 포커스 스타일

## 🔒 보안

- 모든 사용자 입력을 `textContent`로 삽입 (XSS 방지)
- `innerHTML` 미사용
- localStorage 저장 실패 시 `console.warn` 처리

## 📂 파일 구조

```
study-02/
└── index.html   # CSS · JS 인라인 포함 단일 파일 (≈ 44 KB / 1,187 lines)
```
