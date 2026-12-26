# Discovery

Discovery는 막연한 아이디어를 대화로 구체화하는 Codex 스킬입니다.

“이걸 직접 만들어야 할까?” 싶을 때 써 보세요. Codex가 이미 쓸 수 있는 기능을 찾아보고, 직접 만들어 볼 만한 부분을 함께 짚어 봅니다.

Discovery에는 [지침 파일](SKILL.md) 하나만 있으면 됩니다. 별도 스크립트는 없고, Codex가 설정과 권한에 따라 프로젝트 파일을 읽거나 웹을 검색할 수 있습니다. 코드를 바꾸는 일은 구현을 요청할 때까지 미루도록 했습니다.

## 부르는 법

Codex 새 세션에서 `$discovery` 뒤에 떠오르는 고민을 적습니다.

```text
$discovery 매번 작업 창을 열어보는 게 피곤해. 실시간 대시보드랑 알림 서버를 새로 짤까 싶어.
```

```text
$discovery 사진이 너무 쌓여서 비슷한 건 자동으로 한 장만 남기는 기능을 만들까 해.
```

## 동작 흐름

```text
나 ── 아이디어, 상황 ──▶ Codex (SKILL.md)
Codex ── 파일 읽기, 웹 검색 ──▶ 내 환경, 기존 도구
나 ◀── 질문, 비교, 다음 실험 ── Codex
```

## 대시보드를 새로 만들어야 할까?

가상의 작업 관리 앱을 두고 [Codex와 나눈 대화](evals/multi-turn-responses.md#L218)를 줄였습니다.

**나** 매번 작업 창을 열어보는 게 피곤해. 실시간 대시보드랑 알림 서버를 새로 짤까 싶어.

**Codex** 창을 열 때 주로 뭘 확인하세요?

**나** 내가 답해야 할 일이 있는지 봐. 한 번은 그걸 놓쳐서 작업이 두 시간이나 멈췄거든.

**Codex** 앱에서 ‘응답 대기’ 기록을 파일로 내보낼 수 있네요. 대기 상태가 되면 바로 파일에 기록되나요?

**나** 내보내기를 직접 눌러야 파일이 생겨. 외부 서비스도 연결할 수 없어. 그래도 5분 안에는 알고 싶어.

**Codex** 작업 창을 열어두면 새로고침 없이 응답 대기 표시가 자동으로 바뀌나요?

**나** 응. 그런데 방금 관리자가 앱에 ‘내 응답 대기 시 데스크톱 알림’ 설정이 있다고 알려줬어. 아직 켜보진 않았어.

**Codex** 그 설정부터 켜서 시험해 봐요. 창을 최소화한 상태에서 5분 안에 알림이 빠짐없이 오면 대시보드와 서버는 새로 만들지 않아도 돼요.

## 설치와 업데이트

Git과 Codex가 깔린 Linux, macOS, WSL에서 아래 명령을 실행합니다. 이미 설치했다면 기존 폴더를 그대로 씁니다.

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/baekyutae/discovery.git "$HOME/.agents/skills/discovery"
```

새 Codex 세션 목록에 `$discovery`가 보이지 않으면 Codex를 다시 시작하고 [공식 스킬 경로 안내](https://developers.openai.com/codex/skills/)를 확인합니다.

같은 경로에 설치했다면 아래 명령으로 업데이트합니다.

```bash
git -C "$HOME/.agents/skills/discovery" pull --ff-only
```

<details>
<summary>구성과 설계 기준</summary>

- 실행에는 [SKILL.md](SKILL.md)만 쓰며 별도 플러그인이나 다른 스킬에 의존하지 않습니다. [비교용 요청](evals/cases.md), [단일 턴 비교](evals/results.md), [다중 턴 검증](evals/multi-turn.md), [다중 턴 대화 원문](evals/multi-turn-responses.md)은 개발할 때만 참고합니다.
- 막힌 이유에 따라 개념 설명, 장면 비교, 작은 실험을 골라 씁니다. 질문 수나 순서는 고정하지 않습니다.
- 기존 도구로 해결할 수 있는지, 그 도구를 써도 여전히 번거로운 일은 무엇인지 살핍니다. 배우거나 만드는 과정 자체가 목적이라면 직접 구현하는 쪽을 권할 수도 있습니다.
- 방향이 정해지거나 다음 실험이 분명해지면 탐색을 마치고, 손실 가능성이 있는 결정과 미확인 가정을 남깁니다. 모델이 바뀌면 같은 사례로 지침이 여전히 도움이 되는지 다시 비교합니다.

</details>

<details>
<summary>참고한 자료와 반영 범위</summary>

아래 자료에서 판단 원칙을 가져와 이 스킬에 맞게 다시 썼습니다. 각 도구의 실행 절차나 명령어에는 의존하지 않습니다.

| 자료 | 반영한 내용 |
|---|---|
| [Amazon의 AWS CDK 개발 사례](https://aws.amazon.com/blogs/opensource/working-backwards-the-story-behind-the-aws-cloud-development-kit/) · [gstack Office Hours](https://github.com/garrytan/gstack/blob/main/office-hours/SKILL.md.tmpl) | 사용자가 제안한 수단과 실제 목적을 나눕니다. 창작과 학습도 독립적인 목적으로 봅니다. |
| [Superpowers Brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) · [Matt Pocock의 grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) | 동기를 모를 때 선택지를 유도하지 않습니다. 확인 가능한 사실은 에이전트가 찾고 판단이 필요한 부분만 사용자와 이야기합니다. |
| [Google Design의 프로토타이핑](https://design.google/library/simulating-intelligence) · [Matt Pocock의 prototype](https://github.com/mattpocock/skills/blob/main/skills/engineering/prototype/SKILL.md) · [Simon Willison의 블로그 실험](https://simonwillison.net/2026/Feb/20/beats/) | 확인하려는 질문에 따라 예시, 모의 데이터, 시제품의 범위를 정합니다. |
| [OpenSpec Explore](https://github.com/Fission-AI/OpenSpec/blob/main/docs/explore.md) · [Anthropic의 인터뷰 방식](https://code.claude.com/docs/en/best-practices) | 대화로 아이디어를 좁히고 구현과 분리합니다. 별도 명세 파일 작성은 강제하지 않습니다. |
| [Malte Ubl의 Google 설계 문서 해설](https://www.industrialempathy.com/posts/design-docs-at-google/) · [GitHub Spec Kit의 clarify](https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md) | 중요한 대안의 차이와 제외 범위를 남기고 결정에 영향을 주는 불확실성을 먼저 다룹니다. |
| [Agent Skills 작성 가이드](https://agentskills.io/skill-creation/best-practices) · [Anthropic의 컨텍스트 설계](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | 목적과 판단 경계만 지침에 두고 세부 절차와 평가 자료는 따로 둡니다. |
| [Anthropic의 에이전트 평가 방법](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 같은 사례의 기본 응답과 적용 응답을 비교하고 최종 결과와 도구 사용을 함께 확인합니다. |

기술을 권하기 전 실제 대안을 확인하는 조건, 기존 방식의 전제를 다시 보는 기준, 결정을 내리거나 다음 실험을 정하면 멈추는 방식은 사용자 요구와 Gemini Neon과의 설계 토론을 종합해 정했습니다.

</details>
