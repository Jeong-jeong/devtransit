# DevTransit

**AI 기반 개발자 이직 준비 시스템**

Claude Code의 slash command로 동작하는 이직 준비 도구입니다.
코딩 테스트, CS 지식, 모의 면접, 이력서 코칭까지 — 이직 준비의 모든 과정을 체계적으로 관리합니다.

## 주요 기능

- **맞춤 로드맵** — 목표 기업과 일정에 맞는 개인화된 학습 계획
- **코딩 테스트** — 개념 학습 → 퀴즈 → 문제 풀이 → 코드 실행 → 코칭 루프
- **CS 면접 대비** — 면접관처럼 꼬리질문으로 근본까지 파고드는 학습
- **AI 모의 면접** — 기술/행동/시스템디자인 면접 시뮬레이션
- **이력서 코칭** — 100점 만점 분석 + 기업별 맞춤 제안
- **주간 리뷰** — 학습 진행 상황 분석 및 계획 조정
- **면접 복기** — 실제 면접 후 질문/답변 기록 및 약점 분석
- **간격 반복 학습** — CS 개념을 잊을 때쯤 자동 복습 스케줄링

## 설치

Claude Code에서:

```bash
# 1. 마켓플레이스 추가
/plugin marketplace add Jeong-jeong/devtransit

# 2. 플러그인 설치
/plugin install transit@devtransit
```

## 시작하기

설치 후 이것만 실행하세요:

```
/transit:start
```

프로필 설정 → 기업 리서치 → 로드맵 생성 → 대시보드까지 순서대로 안내합니다.
이미 완료된 단계는 자동으로 건너뜁니다.

## 스킬 목록

| 명령어 | 설명 | 사용 예시 |
|--------|------|-----------|
| `/transit:start` | **시작** — 설정~대시보드 올인원 | `/transit:start` |
| `/transit:dashboard` | 대시보드 — 전체 진행 현황 | `/transit:dashboard` |
| `/transit:setup` | 초기 프로필 설정 | `/transit:setup` |
| `/transit:plan` | 맞춤 로드맵 생성 | `/transit:plan` |
| `/transit:target` | 목표 기업 리서치 | `/transit:target 토스` |
| `/transit:algo` | 코딩 테스트 학습 | `/transit:algo --topic dp` |
| `/transit:cs` | CS 지식 퀴즈 | `/transit:cs --topic 네트워크` |
| `/transit:mock` | AI 모의 면접 | `/transit:mock --type tech --target 카카오` |
| `/transit:resume` | 이력서 분석 & 코칭 | `/transit:resume ./이력서.pdf` |
| `/transit:review` | 주간 리뷰 | `/transit:review` |
| `/transit:debrief` | 면접 복기 기록 | `/transit:debrief 카카오` |

## 스킬 상세

### `/transit:algo` — 코딩 테스트 학습

완전한 학습 루프를 제공합니다:

```
개념 학습 → 면접식 퀴즈 → 문제 출제 → 접근법 토론 → 코드 작성 → 실행 테스트 → 코칭
```

- `--topic hash` — 특정 토픽 학습
- `--mock` — 실전 모의고사 모드 (2문제, 60분 타이머)
- `--drill` — 약점 집중 훈련
- `--target 카카오` — 기업 맞춤 난이도
- `--review` — 틀렸던 문제 복습

### `/transit:cs` — CS 지식 퀴즈

면접관처럼 꼬리질문으로 깊이 파고듭니다:

```
개념 설명 → 꼬리질문 (3~5단계) → 답변 분석 → 갈래 확장 → 간격 반복 스케줄링
```

- `--topic javascript` — 특정 토픽
- `--review` — 복습 큐에 있는 개념 복습
- `--save` — 대화 중 배운 CS 개념 자동 저장

### `/transit:mock` — AI 모의 면접

실제 면접과 유사한 환경을 시뮬레이션합니다:

- `--type tech` — 기술 면접
- `--type behavioral` — 행동 면접 (STAR 프레임워크)
- `--type design` — 시스템 디자인 면접
- `--target 토스` — 기업별 면접 스타일 반영

기업별 면접 스타일:
- 토스: 심층적, 기술 선택 근거 중시
- 카카오: 편안한 분위기, 실무 중심
- 당근: 스피드 퀴즈 형식

## 데이터 저장 경로

모든 데이터는 `~/.claude/transit/`에 저장됩니다:

```
~/.claude/transit/
├── profile.json          # 프로필 (연차, 직무, 목표 기업)
├── progress.json         # 전체 진행률
├── roadmap.md            # 학습 로드맵
├── algo/
│   ├── solved.json       # 풀이 기록
│   └── weak_topics.json  # 약점 토픽
├── cs/
│   ├── mastered.json     # 학습 완료 개념
│   ├── quiz_history.json # 퀴즈 기록
│   └── review_queue.json # 복습 스케줄
├── targets/
│   └── {기업명}.md       # 기업 리서치 결과
├── resume/
│   ├── analysis.json     # 이력서 분석 결과
│   └── base.md           # 기본 이력서
├── mock/sessions/        # 모의 면접 기록
├── debriefs/             # 면접 복기 기록
└── reviews/              # 주간 리뷰 기록
```

## 요구 사항

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI)
- Claude Pro / Max / Team 플랜

## 사용 예시

### 대시보드

```
> /transit:dashboard

╔══════════════════════════════════════╗
║         DevTransit 대시보드          ║
╠══════════════════════════════════════╣
║  Day 15 / 180                       ║
║  전체 진행률: ████████░░ 42%         ║
╠══════════════════════════════════════╣
║  코딩 테스트  ██████░░░░ 60%        ║
║  CS 지식      ████░░░░░░ 35%        ║
║  모의 면접    ██░░░░░░░░ 20%        ║
║  이력서       █████░░░░░ 50%        ║
╠══════════════════════════════════════╣
║  오늘의 할 일:                       ║
║  - CS 복습: 네트워크 (TCP/UDP)       ║
║  - 코테: DP 1문제                    ║
╚══════════════════════════════════════╝
```

### 코딩 테스트 학습

```
> /transit:algo --topic hash

📚 해시(Hash) 핵심 개념
━━━━━━━━━━━━━━━━━━━━━

해시 테이블은 Key-Value 쌍을 O(1)에 저장/조회하는 자료구조입니다...

🧠 개념 검증 퀴즈
Q: 해시 충돌이 발생했을 때 체이닝과 개방 주소법의 차이를 설명해주세요.

📝 문제
두 개의 리스트에서 같은 값을 가진 원소의 개수를 구하세요...
```

## FAQ

**Q: 다른 사람의 학습 데이터와 충돌하나요?**
A: 아니요. 모든 데이터는 각 사용자의 `~/.claude/transit/`에 로컬로 저장됩니다.

**Q: 기존 프로필을 수정하고 싶어요.**
A: `/transit:setup`을 다시 실행하면 기존 프로필을 수정할 수 있습니다.

**Q: 특정 기업에 맞춘 준비가 가능한가요?**
A: `/transit:target 기업명`으로 리서치 후, `/transit:plan`으로 맞춤 로드맵을 생성하세요.

## License

MIT
