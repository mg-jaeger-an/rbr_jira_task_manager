# RBR Jira Task Manager

Slack · Notion을 자동으로 스캔하여 **후속 실행이 확실한 항목만** Jira Task로 생성하는 자동화 에이전트입니다.  
현재 **MEP** · **RBR** 두 프로젝트를 지원하며, `JIRA_PROJECT` 환경변수 하나로 프로젝트를 전환합니다.

---

## 목차

1. [아키텍처 개요](#아키텍처-개요)
2. [디렉터리 구조](#디렉터리-구조)
3. [동작 흐름 (스캔 파이프라인)](#동작-흐름-스캔-파이프라인)
4. [증분 스캔 (Watermark)](#증분-스캔-watermark)
5. [Epic Allowlist (epic-targets.json)](#epic-allowlist-epic-targetsjson)
6. [스킵 규칙](#스킵-규칙)
7. [멀티 프로젝트 지원](#멀티-프로젝트-지원)
8. [GitHub Actions (매일 09:00 KST)](#github-actions-매일-0900-kst)
9. [로컬 실행](#로컬-실행)
10. [사전 준비 (Secrets · MCP)](#사전-준비-secrets--mcp)
11. [운영 체크 포인트](#운영-체크-포인트)
12. [파일별 상세 설명](#파일별-상세-설명)

---

## 아키텍처 개요

```
GitHub Actions (매일 09:00 KST)
        │
        ▼
cursor_cloud_run.py          ← 오케스트레이터
   ├─ scan_state.py prepare  ← 증분 워터마크 블록 생성
   ├─ epic_targets.py sync   ← 라이브 Jira JQL로 Epic allowlist 갱신
   └─ Cursor Cloud Agent     ← SKILL.md 규칙 기반 스캔·생성
          ├─ Atlassian MCP   ← Jira Epic/Task 조회·생성
          ├─ Slack MCP       ← 채널 메시지·스레드 읽기
          └─ Notion MCP      ← MG AI meeting notes DB 쿼리
```

에이전트는 **SKILL.md + reference.md + prompt.txt**를 하나의 프롬프트로 받아 실행합니다.  
파일 시스템 접근 없이 프롬프트 내 텍스트만으로 동작하므로 Cloud 환경에서도 안전합니다.

---

## 디렉터리 구조

```
.
├── .cursor/
│   └── skills/
│       └── jira-manager/
│           ├── SKILL.md          # 스캔 규칙 전문 (에이전트 실행 기준)
│           └── reference.md      # JQL 스니펫, 워터마크 사용법, 인벤토리 템플릿
├── .github/
│   └── workflows/
│       └── jira-manager-daily.yml  # MEP + RBR 병렬 스케줄 실행
├── jira manager/
│   ├── cursor_cloud_run.py       # Cursor Cloud 에이전트 오케스트레이터
│   ├── scan_state.py             # Epic별 증분 워터마크 관리 (prepare/lookup/mark/finalize)
│   ├── epic_targets.py           # Jira live JQL → epic-targets.json 동기화
│   ├── prompt.txt                # MEP 프로젝트 실행 지시 프롬프트
│   ├── prompt-rbr.txt            # RBR 프로젝트 실행 지시 프롬프트
│   ├── run-local.sh              # MEP 로컬 실행 스크립트 (Cursor CLI)
│   ├── run-local-rbr.sh          # RBR 로컬 실행 스크립트 (Cursor CLI)
│   ├── run-status.sh             # 실행 상태 관리 (중복 실행 방지)
│   ├── requirements.txt          # Python 의존성 (cursor-sdk 등)
│   ├── state/
│   │   ├── scan-state.json       # MEP 워터마크 상태 파일
│   │   ├── rbr-scan-state.json   # RBR 워터마크 상태 파일
│   │   ├── epic-targets.json     # MEP Epic allowlist
│   │   └── rbr-epic-targets.json # RBR Epic allowlist
│   └── logs/
│       └── YYYY-MM-DD_HHMMSS_run.md  # 실행 로그 (Artifact로 업로드)
└── CLAUDE.md                     # Claude Code 실행 지시
```

---

## 동작 흐름 (스캔 파이프라인)

에이전트는 아래 순서로 Epic을 순회합니다.

### STEP 1 — Jira cloudId 확인
`getAccessibleAtlassianResources`로 `hyperconnect.atlassian.net`의 cloudId를 가져옵니다.

### STEP 2 — 라이브 Epic 목록 조회
```jql
project = RBR AND type = Epic AND status IN ("To Do", "In Progress") ORDER BY key ASC
```
- **Done / Won't Do Epic은 항상 제외**
- 캐시·이전 로그로 Epic을 추정하지 않고 매 실행 live JQL 사용

### STEP 3 — 증분 워터마크 조회
`scan_state.py lookup --epic RBR-n` 으로 Epic별 마지막 스캔 시각을 가져옵니다.  
- 신규 Epic → `2026-05-25`부터 스캔  
- 기존 Epic → `last_scan_unix − 24h` 이후만 스캔

### STEP 4 — Slack 채널 스캔
Epic description에서 채널 ID(`C[A-Z0-9]{8,}`)를 추출합니다.  
`slack_read_channel`로 기간 내 부모 메시지를 읽고, **reply가 있는 메시지는 반드시 `slack_read_thread`** 호출합니다.

### STEP 5 — Notion 스캔
Epic description의 `Notion Tag:` 값(없으면 기본값 `tinder-T&S`)으로  
MG AI meeting notes DB를 날짜 필터 쿼리합니다.  
- **제목에 `1:1`이 포함된 페이지는 무조건 스킵** (fetch·Task 추출 모두 금지)

### STEP 6 — 인벤토리 표 작성 (필수)
`createJiraIssue` 호출 전에 반드시 아래 형식의 표를 작성합니다:

| 근거 permalink | 트랙 태그 | 후속 작업 요약 | 생성? | 스킵/보류 사유 |
|---|---|---|---|---|
| https://…/thread | `[RBR female]` | Female 테스트 마켓 확정 | Y | — |
| https://…/notion | — | 체크박스 미완료 항목 | N | `- [ ]` placeholder |

### STEP 7 — Jira Task 생성
인벤토리 표에서 `생성=Y` 행만 `createJiraIssue` 호출합니다.  
- `projectKey`: `RBR`  
- `parent`: `RBR-n` (해당 Epic)  
- `summary`: 한국어 + 트랙 태그 (예: `[RBR female] Female swiper 테스트 마켓 확정`)  
- `description`: 한국어 + markdown + **스레드 permalink** 포함  
- 생성 후 상태가 Backlog면 `To Do`로 전이

### STEP 8 — 워터마크 갱신
`scan_state.py mark --epic RBR-n` 으로 Epic별 스캔 완료 시각을 저장합니다.

### STEP 9 — Slack 보고
스캔 완료 후 `C08U6RLFJSU` 채널에 결과 요약을 전송합니다 (생성 링크 + 미생성 사유 포함).

---

## 증분 스캔 (Watermark)

Epic별로 독립적인 워터마크를 유지합니다. 글로벌 시각으로 범위를 잡지 않습니다.

```bash
# 워터마크 블록 생성 (실행 전)
JIRA_PROJECT=RBR python "jira manager/scan_state.py" prepare

# Epic별 워터마크 조회
JIRA_PROJECT=RBR python "jira manager/scan_state.py" lookup --epic RBR-7 --slack C08U6RLFJSU --notion-tag tinder-T&S

# 스캔 완료 후 워터마크 저장
JIRA_PROJECT=RBR python "jira manager/scan_state.py" mark --epic RBR-7 --slack C08U6RLFJSU --notion-tag tinder-T&S --notion-date 2026-06-12

# Epic 하나만 초기화
JIRA_PROJECT=RBR python "jira manager/scan_state.py" reset --epic RBR-7

# JQL 결과 외 Epic 워터마크 정리
JIRA_PROJECT=RBR python "jira manager/scan_state.py" prune --keep RBR-2,RBR-7
```

상태 파일: `jira manager/state/rbr-scan-state.json`

---

## Epic Allowlist (epic-targets.json)

삭제/완료된 Epic을 스캔하지 않기 위한 허용 목록입니다.  
매 실행 초에 live JQL로 갱신합니다.

```bash
# 동기화 (JQL 결과 → rbr-epic-targets.json)
JIRA_PROJECT=RBR python "jira manager/epic_targets.py" sync

# 현재 허용 Epic 확인
JIRA_PROJECT=RBR python "jira manager/epic_targets.py" print-prompt
```

파일: `jira manager/state/rbr-epic-targets.json`

---

## 스킵 규칙

아래 항목은 **Task를 생성하지 않습니다**:

| 항목 | 이유 |
|---|---|
| `- [ ]` 미체크 체크박스 한 줄 | 논의·합의 없는 placeholder |
| Done / Won't Do Epic의 자식 | 완료된 Epic은 스캔 대상 제외 |
| Notion 제목에 `1:1` 포함 페이지 | 1:1 미팅 노트 — 비공개 논의 |
| 채널 ID 없는 Epic | Slack 스캔 스킵 (Notion만 시도) |
| reply 없는 Slack 부모 메시지 | 스레드 read 불필요 |

---

## 멀티 프로젝트 지원

`JIRA_PROJECT` 환경변수로 프로젝트를 전환합니다. 기본값은 `MEP`.

| 변수 값 | 프롬프트 파일 | 상태 파일 | Epic allowlist |
|---|---|---|---|
| `MEP` (기본) | `prompt.txt` | `scan-state.json` | `epic-targets.json` |
| `RBR` | `prompt-rbr.txt` | `rbr-scan-state.json` | `rbr-epic-targets.json` |

새 프로젝트 추가 시 `prompt-<project>.txt` 파일만 추가하면 됩니다.

---

## GitHub Actions (매일 09:00 KST)

`.github/workflows/jira-manager-daily.yml`에서 MEP · RBR를 **별도 Job으로 병렬** 실행합니다.

```
09:00 KST (00:00 UTC)
├── run-jira-manager-mep  (JIRA_PROJECT=MEP)
└── run-jira-manager-rbr  (JIRA_PROJECT=RBR)
```

각 Job은 실행 전후로 `scan-state.json`을 Actions Cache에서 restore/save합니다.  
실행 로그는 Artifact(`jira-manager-rbr-log-<run_id>`)로 업로드됩니다.

### 수동 실행
GitHub Actions 탭 → `Jira Manager Daily` → `Run workflow`

---

## 로컬 실행

Cursor CLI(`agent`)가 설치되어 있어야 합니다.

```bash
# RBR 일반 스캔
bash "jira manager/run-local-rbr.sh"

# RBR 전체 스캔 (워터마크 초기화)
bash "jira manager/run-local-rbr.sh" --full

# 특정 Epic만 스캔
bash "jira manager/run-local-rbr.sh" --epic RBR-7

# MEP 스캔
bash "jira manager/run-local.sh"
```

---

## 사전 준비 (Secrets · MCP)

### GitHub Secrets

| Secret | 필수 | 설명 |
|---|---|---|
| `CURSOR_API_KEY` | ✅ | Cursor Cloud 에이전트 실행 키 |
| `SLACK_MCP_CLIENT_ID` | 선택 | 미설정 시 스크립트 기본값 사용 |

### MCP 연결 (cursor.com/agents)

Cloud 런타임에서 아래 MCP를 cursor.com/agents에서 연결·승인합니다:

- **Atlassian** (hyperconnect.atlassian.net) — Jira 조회·생성
- **Slack** — 채널·스레드 읽기, 메시지 전송
- **Notion** — MG AI meeting notes DB 쿼리

---

## 운영 체크 포인트

1. GitHub Actions 탭에서 `run-jira-manager-rbr` Job이 ✅ `Success`인지 확인
2. Artifact `jira-manager-rbr-log-<run_id>` 다운로드
3. 로그에서 아래 항목 확인:
   - Slack/Notion 스캔 통계 (부모 메시지 수, thread 호출 수, Notion 페이지 수)
   - 인벤토리 표 (생성Y/N 근거)
   - Jira 생성 목록 (`RBR-XX: https://hyperconnect.atlassian.net/browse/RBR-XX`)
   - 미생성 사유
   - `needsAuth` 등 MCP 인증 오류 없음
   - 증분 워터마크 블록 및 scan-state 갱신 Epic

---

## 파일별 상세 설명

### `cursor_cloud_run.py`
Cursor Cloud SDK를 통해 에이전트를 실행하는 메인 오케스트레이터입니다.  
- `JIRA_PROJECT` env에 따라 프롬프트 파일·상태 파일을 동적으로 선택  
- `scan_state.py prepare` 결과를 프롬프트에 삽입  
- 실행 완료 후 에이전트 출력에서 Epic 키를 파싱해 `scan_state.py finalize` 호출  
- 실행 결과를 `jira manager/logs/` 아래 마크다운 파일로 저장

### `scan_state.py`
Epic별 증분 스캔 워터마크를 관리합니다.

| 서브커맨드 | 설명 |
|---|---|
| `prepare` | 전체 Epic의 워터마크 블록을 stdout으로 출력 (에이전트 프롬프트에 삽입) |
| `lookup` | 특정 Epic의 스캔 시작 날짜 계산 (신규: 2026-05-25, 기존: last_scan − 24h) |
| `mark` | 스캔 완료 시각 저장 |
| `finalize` | 실행 시작 Unix timestamp로 모든 Epic 워터마크 일괄 갱신 |
| `reset` | Epic 하나 또는 전체 워터마크 초기화 |
| `prune` | allowlist 외 Epic 워터마크 삭제 |
| `show` | 현재 상태 파일 출력 |

### `epic_targets.py`
매 실행 초에 Jira live JQL로 Epic allowlist를 갱신합니다.  
- `sync`: JQL 실행 → `epic-targets.json` 업데이트  
- `print-prompt`: 허용 Epic 목록을 프롬프트 삽입용 텍스트로 출력  
- 401 / invalid_token 시 즉시 종료 (mark 호출 방지)

### `SKILL.md`
에이전트가 따르는 스캔 규칙 전문입니다. 주요 섹션:
- 스캔 대상/제외 기준
- Slack thread-first 스캔 규칙
- Notion 1:1 미팅 노트 제외 규칙
- 인벤토리 표 작성 → createJiraIssue 순서
- 체크박스 `- [ ]` 제외 규칙
- 칸반 컬럼 배치 (Backlog → To Do 전이)

### `reference.md`
JQL 스니펫, 워터마크 CLI 예시, Notion SQL 예시, 인벤토리 표 템플릿, 커버리지 체크리스트, MCP 도구명 목록을 제공합니다.

### `prompt-rbr.txt`
RBR 프로젝트 전용 실행 지시입니다.  
SKILL.md 규칙을 그대로 따르되 프로젝트 키(`RBR`), Slack 채널(`C08U6RLFJSU`), Notion 기본 태그(`tinder-T&S`)를 RBR 값으로 오버라이드합니다.
