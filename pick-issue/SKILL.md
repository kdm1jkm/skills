---
name: pick-issue
description: Show a short, reasoned list of open GitHub issues in the current repository that are ready to work on, let the user pick one, then read it fully and start work on a linked branch. Use when the user wants to choose their next task from the issue tracker ("what should I work on next", "pick an issue", "다음에 뭐 하지", "이슈 하나 골라서 시작하자"). Not for working on an issue the user already named, creating issues, or PR work.
---

# 이슈 골라서 시작하기

사용자가 이미 이슈 번호를 댔다면 목록 단계를 건너뛰고 「인계」로 간다.

## 1. 후보 수집

포크라면(`gh repo view --json isFork,parent`) upstream 저장소를 `-R`로 지정한다. 열린 이슈를 한 번에 받는다.

```sh
gh issue list --state open --limit 100 \
  --json number,title,labels,assignees,milestone,updatedAt,comments,reactionGroups,closedByPullRequestsReferences,blockedBy,isPinned
```

다음 이슈는 후보에서 뺀다.

- 담당자가 있는 이슈
- 연결된 PR이 있는 이슈(`closedByPullRequestsReferences`)
- 다른 이슈에 막힌 이슈(`blockedBy.totalCount > 0`)
- `blocked`, `needs-info`, `more-info-needed`, `wontfix`, `duplicate`류 라벨이 붙은 이슈

## 2. 선별

먼저 맞는 기준 하나를 고른다.

1. `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`, `.github/ISSUE_TEMPLATE`에 작업 선택 지침이 있으면 그것을 따른다.
2. 지침이 없고 라벨이나 milestone 체계가 있으면(`gh label list`) 고정 이슈 > priority 라벨 > 현재 milestone > `good first issue`·`help wanted` > 반응과 댓글 수 순으로 정렬한다.
3. 둘 다 없으면 최근 업데이트 순으로 정렬한다.

## 3. 선택

어느 기준을 썼는지 한 줄로 밝히고, 5~10개를 번호 목록으로 보여준다. 각 항목에는 이슈 번호, 제목, 고른 근거가 된 신호(라벨, milestone, 반응 수 등)를 한 줄로 붙인다. 어느 이슈로 할지 묻고 턴을 끝낸다.

사용자는 목록 번호나 `#123` 형식으로 답할 수 있다. 목록에 없는 이슈 번호를 대면 그 이슈로 진행한다.

## 4. 인계

1. `gh issue view <n> --comments`로 본문과 댓글 전체를 읽고, 언급된 이슈와 PR도 확인한다.
2. 완료 조건을 몇 줄로 다시 정리해 보여준다.
3. `gh issue develop <n> --checkout`으로 이슈에 연결된 브랜치를 만든다. 실패하면 `git switch -c <n>-<짧은-설명>`으로 대신한다.
4. 작업을 시작한다.

자기 배정, 이슈 댓글, 라벨 변경처럼 밖으로 보이는 동작은 사용자에게 먼저 묻는다.

## 실패 경로

- `gh`가 없거나 로그인되지 않음: 설치나 `gh auth login`을 안내하고 멈춘다.
- 원격이 GitHub가 아님: 지원하지 않는다고 알리고 멈춘다.
- 이슈 기능이 꺼짐(`hasIssuesEnabled: false`) 또는 열린 이슈가 0개: 그렇다고 알리고, 원하면 다른 방식으로 다음 작업을 찾자고 제안한다.
- 제외 후 후보가 0개: 제외된 이슈 수와 이유를 알린다.
