# AGENTS.md — 믹스 팩토리 (Mix Factory / 프리믹스 타이쿤 v3) AI 작업 규칙

> Gemini(Antigravity) · Claude Code 등 어떤 AI와 기기(Mac mini / Windows PC)에서 작업하든 동일하게 따르는 프로젝트 규칙입니다.

## 1. 세션 시작 프로토콜
1. `PROGRESS.md`를 먼저 읽어 직전 작업 내용과 다음 할 일을 파악합니다.
2. `ARCHITECTURE.md`에서 `index.html` 내부 모듈 경계(줄 번호 기준)를 확인하고 필요한 섹션만 타겟 수정합니다.
3. 기획 배경이나 추가 작업은 Notion **개인 AI · 크리에이티브 허브** 및 [게임·앱 기획 검토: 프리믹스 타이쿤 & 오캠내캠](https://app.notion.com/p/4063448a1352814e9828fe4d0c9aa7fc)을 참조합니다.

## 2. LLM 역할 분담
- **Gemini Pro (Antigravity)**: `index.html` 전체(4,403줄) 컨텍스트 파악, 시나리오·밸런스·경제 모델 리서치, UI/화면 점검, Notion 허브 문서/보드 동기화
- **Claude Pro (Claude Code)**: `PT.simulate` 시뮬레이터·스케줄링/IBC 로직·캔버스 렌더러의 정밀 수정 및 리팩토링, 개발자 노트·CEO 피드백 문구 다듬기

## 3. 코드 수정 주의사항
- 현재 **빌드 도구 없는 단일 정적 HTML(`index.html`) + `.nojekyll`** 구조로 GitHub Pages에 바로 배포됩니다.
- 수정 시 기존 `localStorage` 저장 키(`premix-tycoon-v3`, `premix-tycoon-board`, `premix-tycoon-nick`)와 `G.migrate(v)` 호환성을 깨지 않도록 주의합니다.
- 4,403줄 단일 파일이므로 불필요한 전체 재작성은 피하고, 수정할 섹션(기준 데이터 / 시뮬레이터 / 게임 로직 / 캔버스 / UI)을 명확히 좁혀서 편집합니다.
- 향후 기능이 커지면 ES Modules 또는 Vite 구조로 분리할지 먼저 사용자와 합의 후 진행합니다.

## 4. 세션 종료 프로토콜
1. `PROGRESS.md` 갱신 (완료 항목, 수정한 줄/모듈, 다음 작업)
2. 중요한 마일스톤이나 밸런스 변경 시 Notion `지식 · 개발일지`에 기록 및 `프로젝트 · 작업 보드` 상태 반영
3. `cyanistlab/mix-factory`는 **public 저장소**이므로, 커밋/푸시 전 개인 정보나 미공개 기획이 섞이지 않았는지 반드시 확인합니다.
