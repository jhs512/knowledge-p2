---
id: playbook-personal-winbash-paths
type: playbook
local_type: ""
namespace: personal
title: Windows + git bash에서 경로/리다이렉션 깨짐 방지
visibility: public
status: active
confidence: 0.95
created: 2026-06-08
updated: 2026-06-08
tags: [windows, git-bash, claude-code, shell, troubleshooting]
edges:
  - { type: part_of, target: pillar-personal-foundation }
summary: Windows git bash에서 백슬래시 경로와 2>nul이 깨지는 원인과 회피 절차.
---

## Body

**증상.** Claude Code의 Bash 툴에서 Windows 백슬래시 경로를 쓰면 명령이 깨진다.

```
ls C:\Users\jangk\projects\knowledge\vault\_system\ 2>nul
→ ls: cannot access 'C:Usersjangkprojectsknowledgevault_system 2': No such file or directory
```

**원인 (3중 복합).**

1. **백슬래시 = 이스케이프 문자.** git bash(POSIX 셸)에서 `\`는 경로 구분자가 아니다.
   `\U \j \p …`가 다음 글자를 이스케이프하며 백슬래시가 사라져 `C:Usersjangk...`로 붕괴.
2. **`\ ` (백슬래시+공백)이 공백을 이스케이프.** `_system\ 2>nul`의 끝 `\ `가 공백을
   리터럴화해 `_system 2`를 한 인자로 합침 → 리다이렉션이 일어나지 않고 경로 끝에 ` 2`가 붙음.
3. **`nul`은 cmd.exe 전용.** git bash의 널 디바이스는 `/dev/null`. `2>nul`은 `nul` 파일을 만들 뿐.

**해결 절차 (우선순위 순).**

1. **전용 툴 우선** — 파일 나열/검색은 `ls`/`find` 대신 Glob·Read 툴 사용 (하네스 권장).
2. **forward slash** — Bash가 꼭 필요하면 `C:/Users/jangk/...`로.
3. **따옴표로 감싸기** — `ls "C:/Users/jangk/projects/knowledge/vault/_system/"`.
4. **널 디바이스** — `2>nul` → `2>/dev/null` (stderr는 툴이 캡처하므로 보통 불필요).
5. **PowerShell 사용** — 이 환경의 primary 셸. Windows 네이티브 경로는 PowerShell이 안전.

이 playbook은 root [[pillar-personal-foundation]]의 `part_of`이다.
