---
type: document
access_id: cloud-fs
title: Access profile - cloud-fs (cloud file-system MCP)
updated: 2026-12-30
---

# 접근 프로파일: cloud-fs

cloud-fs(cloud file-system)는 구글 드라이브와 원드라이브를 드라이브 문자(G:, O: ...)에 마운트해 파일 시스템
명령으로 읽고 쓰게 하는 MCP 서버다. 서버는 https://cloud-fs.proofer.tech/mcp 이고, 로그인은 구글 계정, 드라이브
권한은 마운트마다 따로 받는다. 마운트 표는 cloud-fs 워크스페이스(개인 `me` 또는 팀)에 묶인다. 같은 문자라도
워크스페이스가 다르면 다른 마운트다.

## 선언

```yaml
ws_access: cloud-fs
ws_access_source: "gdrive:팀 프루퍼"
```

`ws_access_source` 는 cloud-fs 마운트 원본 문법이다. `gdrive:<공유 드라이브 이름>[/폴더]`, `gdrive:/폴더` 는 내
드라이브, `onedrive:/[폴더]` 는 개인 원드라이브(`onedrive:OneDrive` 라고 쓰면 OneDrive 라는 SharePoint 라이브러리로 읽혀 실패한다), `onedrive:<사이트>[/라이브러리]` 는 SharePoint. 드라이브 문자는 적지 않는다. 생략하면 어느 마운트든 루트에 이 선언이 있으면
워크스페이스로 본다.

## 능력

| 능력 키 | 값 | 근거 |
|---|---|---|
| `tools` | cloud-fs MCP 의 `exec`(posix, cmd, PowerShell 명령줄)와 `fs_*` 기본 연산. 도구 이름 앞부분은 하네스가 붙인 커넥터 이름이다(Claude Code `mcp__cloud-fs__exec`, claude.ai 커스텀 커넥터 `mcp__cloud_file-system_cloud-fs__exec`) | 실측 2026-12-30 |
| `root_lookup` | `mount` 출력 `<원본> on <문자>: type <서비스> (...)` 에서 `ws_access_source` 와 같은 원본의 문자. 그 문자의 루트가 WS | 실측 2026-12-30 |
| `lazy_hydration` | no. 서버가 서비스 API 로 읽는다. 빈 결과는 빈 결과다 | 설계 |
| `path_normalization` | 서버가 NFC 로 저장하고 비교한다 | cloud-fs 스펙 "이름 규칙" |
| `delete` | 휴지통으로만. 영구 삭제는 없다. `cfs restore` 로 되돌린다 | cloud-fs 스펙 |
| `private_folders` | 서버가 막는다. 마운트 옵션 `hide_private`(기본 켬)이 `_` 폴더를 목록, 찾기, 검색에서 빼고 열기를 거부한다. GUIDE §3-B 가 이 길에서는 실제 접근 제어가 된다 | 실측 2026-12-30: G:, O: 모두 `_` 폴더가 목록에 없음 |
| `protocol_cluster` | 읽기는 `cfs ontology [경로]`(exec) 또는 `fs_ontology` 로만. WS 루트를 현재 위치로 두고 `_context-protocol/` 안의 상대 경로를 준다. 일반 경로로는 `Permission denied`. 이 통로는 쓰기를 받지 않는다. 고치기는 아래 "프로토콜 클러스터 유지보수" | 실측 2026-12-30 |
| `conflict` | 읽은 판과 현재 판이 다르면 원본은 두고 `이름 (1).확장자` 사본으로 쓰고 경고한다. `fs_read` 가 준 판을 `fs_write` 의 `if_version` 에 넘긴다 | cloud-fs 스펙 "쓰기 충돌 처리" |
| `native_doc_stubs` | 구글 문서, 시트, 슬라이드는 `cfs export` 또는 `fs_export` 로 텍스트를 받는다 | 미실측 |
| `missing` | cloud-fs 도구가 세션에 없으면 멈추고 "이 워크스페이스는 cloud-fs 로만 읽고 쓴다. cloud-fs 커넥터를 연결해 달라" 고 한 번 알린다 | 설계 |

명령 해석기는 셸이 아니다. `$( )` 같은 명령 치환은 받지 않는다(실측). 한 명령은 240초에 멈추고 그때까지 바꾼 것은 남는다.

## 세션 진입

1. `mount` 로 마운트 표를 본다. `ws_access_source` 와 같은 원본이 붙은 문자가 이 세션의 WS 루트다.
2. 없으면 그 원본을 마운트한다. `mount -t gdrive "gdrive:팀 프루퍼" G:` 처럼. 서버가 동의 링크를 돌려주면 사용자에게
   건네고 기다린다. 링크는 15분 유효하고 한 번만 눌러야 한다.
3. `<문자>:/CONTEXT.md` 를 읽고 따른다. 서버도 같은 안내를 `mount` 출력과 MCP instructions 에 싣는다.
4. 이후 이 WS 의 일은 모두 cloud-fs 로 한다. GUIDE §5 의 `host_file_tool`, 백엔드 `connector`, 동기화 폴더는 이 WS 에
   쓰지 않는다.

팀 워크스페이스에 마운트한 경우 `cfs ws use <팀>` 이나 `exec` 의 `workspace` 입력으로 그 워크스페이스를 고른 뒤 1 부터 한다.
팀원은 각자 자기 계정으로 처음 접근할 때 한 번 동의한다.

## 꺼지는 코어 규칙

이 길에서는 다음 규칙이 이 WS 에 대해 꺼진다. 하네스와 백엔드 프로파일이 켜 두었어도 그렇다.

- GUIDE §4.1, §4.2 하이드레이션 대응과 "샌드박스 셸의 빈 결과는 증거가 아니다"
- GUIDE §4.4 NFC/NFD 직접 처리
- GUIDE §4.5 마운트 삭제 불가 우회(`proxy_mount`)
- GUIDE §5 호스트 측 도구 강제

## 프로토콜 클러스터 유지보수

cloud-fs 는 `_context-protocol/` 쓰기를 받지 않는다. 그래서 SETUP, MIGRATE 처럼 프로토콜 파일을 고치는 일만은 이 길의
예외다. 사용자가 설치나 마이그레이션을 시킨 세션에서, 하네스의 `host_file_tool` 이나 백엔드 커넥터로
`_context-protocol/` 안만 고친다. 그 밖의 WS 파일(CONTEXT.md, 포털, memory 등)은 그 세션에서도 cloud-fs 로 쓴다.

## 다른 길 끊기

규칙만으로는 다른 도구로 가는 것을 막지 못한다. 이 WS 를 쓰는 세션에서 다른 길을 연결하지 않는다.

- Claude 프로젝트, claude.ai: 그 프로젝트에서 Google Drive 커넥터처럼 같은 저장소에 닿는 커넥터를 끄고, 스레드에
  WS 폴더를 연결하지 않는다.
- Claude Code: `.claude/settings.json` 의 `permissions.deny` 에 동기화 폴더 경로의 `Read`, `Edit`, `Write` 와 같은 저장소의
  커넥터 도구를 넣는다.
- Cowork: WS 폴더를 연결하지 않고 cloud-fs 커넥터만 쓴다.

## 남은 실측

- `native_doc_stubs`: 구글 문서 내보내기
- `ws_access_source` 판별이 원드라이브 마운트에서도 맞는지
- 팀 워크스페이스에 마운트한 WS 에서 서버 안내가 뜨는지
