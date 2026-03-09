---
description: "DevTransit 초기 프로필 설정. 이직 준비를 위한 기본 정보를 수집합니다."
allowed-tools: [AskUserQuestion, Read, Write, Bash, Glob]
---

# DevTransit Setup — 초기 프로필 설정

이직 준비를 위한 프로필을 설정합니다. AskUserQuestion을 사용하여 대화형으로 정보를 수집하고, `~/.claude/transit/profile.json`에 저장합니다.

## 실행 프로세스

### 1. 기존 프로필 확인

먼저 `~/.claude/transit/profile.json`이 존재하는지 확인합니다.
- 존재하면: 기존 프로필을 보여주고 수정할지 새로 만들지 물어봅니다.
- 없으면: 새 프로필 생성을 시작합니다.

### 2. 정보 수집 (AskUserQuestion)

다음 정보를 AskUserQuestion으로 순차적으로 수집합니다. 한 번에 최대 4개 질문까지 가능하므로 2라운드로 나눕니다.

**라운드 1:**

질문 1 - 현재 연차
- header: "연차"
- options: ["1~2년차 (주니어)", "3~5년차 (미드레벨)", "6~8년차 (시니어)", "9년차 이상 (스태프+)"]

질문 2 - 주력 직무
- header: "직무"
- options: ["Frontend", "Backend", "Fullstack", "DevOps/Infra"]

질문 3 - 이직 목표 시기
- header: "목표 시기"
- options: ["1개월 이내", "3개월 이내", "6개월 이내", "천천히 준비"]

질문 4 - 코딩 테스트 자신감
- header: "코테 수준"
- options: ["거의 안 풀어봄", "프로그래머스 Lv1", "프로그래머스 Lv2", "프로그래머스 Lv3+"]

**라운드 2:**

질문 1 - 주력 기술 스택 (multiSelect: true)
- header: "기술 스택"
- options: ["React/Next.js", "TypeScript", "Vue/Nuxt", "Node.js"]
- 사용자가 Other로 추가 입력 가능

질문 2 - 면접 경험
- header: "면접 경험"
- options: ["면접 경험 없음", "1~2회 경험", "3회 이상 경험", "최근 6개월 내 면접 봄"]

**라운드 3 (자유 입력):**

질문 - 목표 기업
- header: "목표 기업"
- options: ["대기업 위주 (네카라쿠배당토)", "중견/스타트업 위주", "외국계 위주", "아직 정하지 않음"]

이후 구체적인 기업명을 자유 입력으로 받습니다:
"관심 있는 기업을 알려주세요. (쉼표로 구분, 예: 카카오, 토스, CJ올리브영)"

### 3. 프로필 저장

수집한 정보를 JSON으로 구조화하여 저장합니다:

```json
{
  "createdAt": "2026-03-07",
  "updatedAt": "2026-03-07",
  "experience": "3~5년차 (미드레벨)",
  "role": "Frontend",
  "techStack": ["React/Next.js", "TypeScript", "Node.js"],
  "targetTimeline": "6개월 이내",
  "codingTestLevel": "프로그래머스 Lv2",
  "interviewExperience": "1~2회 경험",
  "targetCompanyType": "대기업 위주 (네카라쿠배당토)",
  "targetCompanies": ["카카오", "토스", "CJ올리브영", "당근"],
  "completedSetup": true
}
```

저장 경로: `~/.claude/transit/profile.json`

### 4. 디렉토리 초기화

필요한 디렉토리가 없으면 생성합니다:
```bash
mkdir -p ~/.claude/transit/{targets,algo/problems,cs,mock/sessions,resume,debriefs}
```

### 5. 초기 progress.json 생성

```json
{
  "startDate": "2026-03-07",
  "dayCount": 1,
  "algo": {
    "solved": 0,
    "correct": 0,
    "weakTopics": [],
    "strongTopics": []
  },
  "cs": {
    "mastered": [],
    "reviewQueue": [],
    "totalQuizzes": 0
  },
  "mock": {
    "sessions": 0,
    "averageScore": null
  },
  "resume": {
    "score": null,
    "versions": []
  },
  "debriefs": []
}
```

저장 경로: `~/.claude/transit/progress.json`

### 6. 완료 메시지

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  DevTransit 설정 완료!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

프로필 요약:
  연차: [experience]
  직무: [role]
  스택: [techStack]
  코테: [codingTestLevel]
  목표: [targetTimeline]
  기업: [targetCompanies]

다음 단계:
  /transit-target <기업명>  → 목표 기업 리서치
  /transit-plan            → 맞춤 로드맵 생성
  /transit-algo            → 코딩 테스트 학습 시작
```

## 주의사항
- 모든 데이터는 `~/.claude/transit/`에 로컬 저장됩니다.
- 프로필은 언제든 `/transit-setup`을 다시 실행하여 수정할 수 있습니다.
- 한국어로 모든 안내를 진행합니다.
