---
name: pick-issue
description: Show a short, reasoned list of open GitHub issues in the current repository that are ready to work on, let the user pick one, then read it fully and start work on a linked branch. Use when the user wants to choose their next task from the issue tracker ("what should I work on next", "pick an issue", "다음에 뭐 하지", "이슈 하나 골라서 시작하자"). Not for working on an issue the user already named, creating issues, or PR work.
---

# GitHub 이슈 선택과 착수

사용자가 이미 이슈 번호를 지정했다면 목록 단계를 건너뛰고 인계 단계로 바로 이동한다.

## 후보 수집

포크 저장소라면(`gh repo view --json isFork,parent`) upstream 저장소를 `-R`로 지정한다. 열린 이슈를 한 번에 조회한다.

```sh
gh issue list --state open --limit 100 \
  --json number,title,labels,assignees,milestone,updatedAt,comments,reactionGroups,closedByPullRequestsReferences,blockedBy,isPinned
```

다음 이슈는 후보에서 제외한다.

- 담당자가 지정된 이슈
- 연결된 PR이 있는 이슈(`closedByPullRequestsReferences`)
- 다른 이슈에 의해 차단된 이슈(`blockedBy.totalCount > 0`)
- 차단, 추가 정보 필요, 보류, 중복 등 즉시 착수할 수 없는 성격의 라벨이 지정된 이슈

## 선별

적용 가능한 기준 하나를 우선순위에 따라 선택한다.

1. `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`, `.github/ISSUE_TEMPLATE`에 작업 선택 지침이 있으면 그것을 따른다.
2. 지침이 없고 라벨이나 milestone 체계가 있으면(`gh label list`) 고정 이슈, priority 라벨, 현재 milestone, `good first issue`와 `help wanted` 라벨, 반응과 댓글 수 순으로 정렬한다.
3. 둘 다 없으면 최근 업데이트 순으로 정렬한다.

## 선택

적용한 기준을 한 줄로 밝히고, 상위 5–10개를 번호 목록으로 제시한다. 각 항목에는 이슈 번호, 제목, 선정 근거가 된 신호를 한 줄로 함께 적는다. 진행할 이슈를 묻고 턴을 종료한다.

사용자는 목록 번호나 `#<번호>` 형식으로 답할 수 있다. 목록에 없는 이슈 번호를 지정하면 해당 이슈로 진행한다.

## 인계

1. `gh issue view <n> --comments`로 본문과 댓글 전체를 읽고, 언급된 이슈와 PR도 확인한다.
2. 완료 조건을 몇 줄로 정리해 제시한다.
3. `gh issue develop <n> --checkout`으로 이슈에 연결된 브랜치를 생성한다. 실패하면 `git switch -c <n>-<짧은-설명>`으로 대신한다.
4. 작업을 시작한다.

담당자 배정, 댓글 작성, 라벨 변경 등 저장소 상태를 외부에 변경하는 동작은 사용자에게 먼저 확인한다.

## 실패 경로

- `gh`가 없거나 로그인되지 않음: 설치나 `gh auth login`을 안내하고 중단한다.
- 원격이 GitHub가 아님: 지원하지 않는다고 알리고 중단한다.
- 이슈 기능이 비활성화됨(`hasIssuesEnabled: false`) 또는 열린 이슈가 0개: 해당 상태를 알리고, 원하면 다른 방식으로 다음 작업을 찾자고 제안한다.
- 제외 후 후보가 0개: 제외된 이슈 수와 이유를 알린다.
