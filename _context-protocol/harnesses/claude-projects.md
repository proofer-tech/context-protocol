---
type: document
harness_id: claude-projects
title: Harness profile - Claude projects (coordinator + threads)
updated: 2026-12-30
---

# 하네스 프로파일: Claude 프로젝트

claude.ai 의 프로젝트. 사용자와 대화하는 코디네이터(프로젝트 채팅)와, 일 하나씩을 맡는 스레드가 따로 돈다.
둘 다 클라우드 컨테이너에서 돌고, 스레드는 사용자 컴퓨터의 폴더에 붙을 수 있다. 에이전트 하나가 폴더 하나를
여는 하네스가 아니라서 역할을 나눠 선언한다(agent-harness.md "다역할 하네스", 8.8).

판별 신호: `mcp__hearthbot__*` 도구가 있으면 이 하네스다. 역할은 자기 도구로 정한다. 스레드를 시작할 수 있고
사용자 기기 도구(`mcp__remote-devices__*`)가 없으면 coordinator, 스레드 안에서 돌면 thread 다.

## 공통

| 능력 키 | 값 | 근거 |
|---|---|---|
| `entry_file` | none | 실측(2026-12-05, 스레드 두 개): 작업 디렉토리 `/home/user`, 포털 미로드 |
| `import_syntax` | none | |
| `agent_memory` | 프로젝트 메모리. 소유자의 Claude 메모리 설정을 따르고 코디네이터와 스레드가 같이 쓴다 | 문서와 코디네이터 진술 |
| `bootstrap_block` | yes. 프로젝트 지침이 유일한 진입이다. 아래 "붙여넣기 지침" | 실측: 스레드 세션 맥락에 지침 원문이 그대로 들어온다. 문서: 지침은 새로 시작하는 세션부터 적용된다 |
| `proxy_mount` | 역할별 | |

## role: coordinator

| 능력 키 | 값 | 근거 |
|---|---|---|
| `ws_reach` | read: gdrive 백엔드 WS 는 connector(Google Drive 커넥터), 그 밖의 백엔드는 delegated. write: delegated | 실측(2026-12-05): 코디네이터와 스레드가 각각 Drive 커넥터로 팀 WS 루트 CONTEXT.md 를 검색하고 본문을 읽었다. 권한은 canEdit false. 코디네이터 진술: 기기 도구(device_bash, DC) 없음, OneDrive WS 는 커넥터로 닿지 않음 |
| `ws_reach` (ws_access: cloud-fs, 8.9) | read: direct, write: direct. cloud-fs 커넥터로 WS 를 직접 읽고 쓴다. 백엔드가 gdrive 든 onedrive 든 같다. 이때 위 행 대신 이 행을 쓰고 Google Drive 커넥터는 이 WS 에 쓰지 않는다(GUIDE §0-C) | 실측(2026-12-30): 코디네이터와 스레드가 cloud-fs 커스텀 커넥터로 팀 WS(G:)와 OneDrive WS(O:)를 읽고, 스레드가 팀 WS 에 썼다 |
| `ws_reach.via` | 새 스레드 시작. 프로젝트에서 승인된 WS 폴더를 지정하고, 지시에 "CONTEXT.md 부터" 와 할 일만 담는다. 어디에 둘지, 어떻게 분류할지는 넣지 않는다 | 실측(스레드가 그렇게 시작됐다). 폴더가 붙는 조건은 미확인 |
| `host_file_tool` | none | |
| `proxy_mount` | 해당 없음 | |
| `fs_write` | no (WS 기준) | 실측: 커넥터 canEdit false |
| `ask_tool` | 결정 카드 | 코디네이터 진술 |
| `deliver_file` | 스레드가 붙인 산출물을 이어 전달 | 문서 |

## role: thread

| 능력 키 | 값 | 근거 |
|---|---|---|
| `ws_reach` | read: direct, write: direct. 사용자 기기가 온라인이고 host_file_tool 이 WS 에 닿을 때. 안 닿으면 WS 폴더 접근을 한 번 요청하고, 그래도 안 되면 none 으로 행동하고 보고한다 | 실측(2026-12-05): OneDrive-개인 폴더에 붙은 스레드에서 DC 로 연결 안 된 팀 WS 를 읽었다 |
| `host_file_tool` | 클라우드 Cowork 와 같다. 연결 폴더는 `device_bash`, Errno 35 deadlock 이면 Desktop Commander 로 재시도. 연결 안 된 WS 는 Desktop Commander | 실측: device_bash 읽기가 한 스레드에서는 deadlock, 다른 스레드에서는 바로 성공(하이드레이션 락, GUIDE §4.2). DC 읽기는 둘 다 성공 |
| `proxy_mount` | yes | 문서(device_bash 삭제는 승인 전 거부) |
| `fs_write` | yes | 실측 |
| `ask_tool` | 결정 카드(`request_decision`). AskUserQuestion 없음 | 실측(도구 목록) |
| `deliver_file` | WS 개념 폴더에 쓰고 `computer://` 링크. 링크는 그 폴더가 스레드에 연결돼 있어야 열린다. 채팅 첨부는 `/mnt/project-files/` 를 거친다 | 실측 |
| `agent_memory` | 프로젝트 메모리 | 문서 |

WS 가 `ws_access: cloud-fs` 를 선언했으면(GUIDE §0-C) 스레드도 그 WS 에는 `host_file_tool` 대신 cloud-fs 커넥터를 쓴다.

Remote Control 세션은 역할이 아니다. 사용자 기기의 Claude Code 이므로 [[claude-code]] 프로파일을 쓴다.

## 역할 사이의 규칙

- 코디네이터는 팀 WS 처럼 커넥터로 읽을 수 있는 WS 는 직접 읽고 답한다(GUIDE §3-A). 스레드는 쓰기, 호스트 측 검색,
  커넥터가 닿지 않는 WS 에만 띄운다.
- 스레드는 코디네이터 메모보다 WS 정본을 따른다. 어긋나면 정본대로 하고 무엇이 어긋났는지 보고한다(GUIDE §3-A).
  계기: 2026-12-05, 스레드가 코디네이터의 "원문과 같은 폴더에" 지시를 정본과 대조하지 않고 따라 회사 문서를
  개인 WS 에 썼다.
- 워크스페이스가 둘 이상이면 질문이 어느 쪽 정본인지 각 CONTEXT.md 의 정본 경계로 정하고 그 폴더로 스레드를 띄운다.

## 붙여넣기 지침

프로젝트 지침에 아래 기본 블록을 넣는다. `<WS>` 는 그 사람 컴퓨터의 워크스페이스 절대경로다. 절대경로는
워크스페이스 파일에 적지 않고 각자의 프로젝트 지침에만 둔다. 워크스페이스가 둘 이상인 프로젝트는 선택 블록을
더한다. 이 글은 포털과 같은 규약을 따른다. 규칙을 늘리지 않고 정본과 이 프로파일로 보낸다.

기본 블록

```
This Claude project works with a context-protocol workspace on the user's computer.
Workspace root: <WS>

1. The rule canon is <WS>/CONTEXT.md. No portal file is auto-loaded in this product, so this block is the only entry.
2. Harness: claude-projects. Find your role from your tools: the project chat session is "coordinator", a thread is "thread". Profile: <WS>/_context-protocol/harnesses/claude-projects.md.
3. Coordinator: if this workspace is on Google Drive, read CONTEXT.md and the memory router through the Google Drive connector at session start, and answer workspace questions (the user's own work, status, past decisions, scheduled-job results) from the workspace files. Do not open anything under a folder whose name starts with "_" (except _context-protocol). For writes, host-side search, or a workspace the connector cannot reach, start a thread with folder access to the workspace root. Until the workspace is checked, say you have not checked yet; never say something does not exist, and do not go to mail or other connectors first. Volatile live facts that the workspace does not own go to their live source directly.
4. Thread: read CONTEXT.md and follow it before any other work. The coordinator's note says what to do; where to put things and how to classify them come from CONTEXT.md. If the note conflicts with the workspace canon, follow the canon and report the difference. If you cannot reach the workspace, request the folder once, then report that you could not reach it.
5. Recording: durable facts go into the workspace through a thread, never into project memory. Coordinator answers end with "기록: 위임 (<thread>)" when a fact was handed to a thread.
```

선택 블록(워크스페이스가 `ws_access: cloud-fs` 일 때, 8.9). 기본 블록 3, 4 의 읽는 길을 바꾼다

```
This workspace declares ws_access: cloud-fs. Every session reads and writes it only through the cloud-fs connector (profile <WS>/_context-protocol/access/cloud-fs.md, read it with `cfs ontology access/cloud-fs.md`). Do not use the Google Drive connector, Desktop Commander or a connected folder for it. If the cloud-fs connector is missing, stop and say so.
```

선택 블록(워크스페이스가 둘 이상일 때)

```
Second workspace root: <path>. Which workspace owns a question is decided by the canon-boundary section of each CONTEXT.md; start the thread on the owning workspace.
```

## 남은 실측

`proposals/claude-projects-대응-제안-v2.md`(프로토콜 워크스페이스) 4 절. 코디네이터의 `/mnt/project-files/` 쓰기,
스레드에 폴더가 붙는 조건, 프로젝트 메모리를 켰을 때 주입 형태, 지침 교체 뒤 코디네이터가 L3 보다 WS 를 먼저
보는지, 커넥터 검색에서 `_` 폴더를 걸러내는지, 스레드가 코디네이터 메모보다 정본을 따르는지.
