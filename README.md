# flowwork-workdata

[flowwork](https://github.com/geeshow/flowwork)의 워크플로우 설정 데이터 저장소.
소스코드와 설정 데이터를 분리해, 워크플로우·API 콜렉션 변경을 코드와 독립적으로 버전 관리합니다.

## 구조

```
flowwork-workdata/
├── workflows/           # 워크플로우 정의 — {도메인}/{업무}/{id}.json
├── api-collections/     # API 콜렉션 — {workspace}/{collection-id}.json
├── domains.json         # 도메인 → 팔레트 색상 id 매핑
└── executions/          # 실행 이력 (.gitignore — 런타임 생성, 커밋하지 않음)
```

## 브랜치 체계

| 브랜치 | 역할 |
|---|---|
| `master` | **운영 데이터** — flowwork "워크플로우" 메뉴(실행)가 읽는 트리 |
| `develop` | 편집 기준 — flowwork "편집" 메뉴의 기본 뷰, feature 머지 대상 |
| `feature/*` | 수정 작업 — 편집 메뉴의 수정 모드에서 생성/커밋/머지 |

flowwork 서버는 `{FLOWWORK_DATA_DIR}-edit` 경로에 develop/feature용 git worktree를
자동 생성해 편집에 사용합니다. 운영 반영은 develop → master 병합으로 진행합니다.

## flowwork 서버 연결

flowwork 서버가 이 디렉토리를 데이터 경로로 사용하도록 `FLOWWORK_DATA_DIR`를 설정합니다.

```bash
# flowwork/server/.env
FLOWWORK_DATA_DIR=/path/to/flowwork-workdata
```

설정하지 않으면 서버는 기본값인 `flowwork/server/data`를 사용합니다.

## 주의

- 워크플로우/콜렉션의 시크릿은 `vault://scope/key` 참조만 저장합니다. 실제 값은 절대 커밋하지 마세요.
- `executions/`는 실행 이력(입력값 포함)이 append 되는 런타임 디렉토리로, 커밋 대상이 아닙니다.
