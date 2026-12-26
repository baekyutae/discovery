# Discovery

무엇을 만들지 아직 설명하기 어려울 때 쓰는 Codex 스킬이다. 기존 기능으로 충분하다면 거기서 멈추고, 다른 방식으로 얻을 가치가 있다면 직접 확인할 수 있는 작은 실험을 제안한다.

```text
$discovery 작업 목록을 확인하러 자꾸 창을 바꾸게 돼.
대시보드를 하나 더 만들면 편해질까? 내가 개입할 때만 알고 싶어.
```

이 경우 필터의 종류보다 **언제 사용자가 개입해야 하는지**가 더 중요하다. 등록 알림과 응답 대기 기록이 있다면 실제로 개입한 순간과 비교해 볼 수 있다. 반대로 같은 화면이라도 관전이 목적이라면 알림으로 대체해도 원하는 경험을 얻기 어렵다. 같은 기술을 두고도 사용 목적에 따라 다른 결론에 도달해야 한다.

## 설치와 사용

Git과 Codex가 설치된 Linux, macOS, WSL에서 아래 명령을 실행한다. 이미 Discovery를 설치했다면 중복 설치를 피하고 기존 설치본을 사용한다.

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/baekyutae/discovery.git "$HOME/.agents/skills/discovery"
```

새 Codex 세션에서 `$discovery` 뒤에 떠오르는 아이디어를 적는다. 목록에 보이지 않으면 Codex를 다시 시작하고 [공식 스킬 경로 안내](https://developers.openai.com/codex/skills/)를 확인한다.

위 방법으로 설치했다면 다음 명령으로 업데이트할 수 있다.

```bash
git -C "$HOME/.agents/skills/discovery" pull --ff-only
```

## 구성

- [SKILL.md](SKILL.md)에 실행 지침을 모두 담았다. 별도 플러그인이나 다른 스킬이 필요하지 않다.
- 이 문서는 설계 의도와 출처를 설명한다. [비교용 요청](evals/cases.md), [단일 턴 비교](evals/results.md), [다중 턴 검증](evals/multi-turn.md)은 개발할 때만 쓴다. 실행 지침에서는 이 자료들을 불러오지 않는다.

## 무엇을 고정했나

**대화가 막힌 이유에 맞춰 수단을 바꾼다.** 사용자가 개념을 모르면 결정에 필요한 부분을 설명한다. 취향을 설명하기 어렵다면 서로 다른 장면을 보여준다. 실제로 가능한지 불확실하면 자료를 확인하거나 무엇을 실험할지 좁힌다. 질문 수나 진행 순서는 정하지 않았다.

**기존 기능의 적합성과 더 나은 경험을 따로 판단한다.** 기술을 권할 때는 실제로 확인한 근거가 필요하다. 기존 도구가 기능을 모두 갖췄더라도 사용자가 여전히 해야 하는 일이 남아 있는지 살핀다. 기존 부품을 조합하거나 과정을 생략하는 편이 유리할 수도 있다. 기술을 배우거나 창작하는 일이 목표라면 직접 만드는 과정도 이득에 포함한다.

**탐색의 종료와 구현의 시작을 구분한다.** 결정을 내리기에 충분하거나 다음 실험이 분명하면 탐색을 끝낸다. 손실 가능성이 있는 결정과 아직 확인하지 못한 가정을 명시한다. 탐색만 요청한 경우 실제 제품은 바꾸지 않는다.

질문 순서, 검색 도구, 대안 개수, 문서 양식은 모델이 선택한다. 모델이 바뀌면 같은 사례를 다시 비교해 지침이 판단에 여전히 도움이 되는지 확인한다.

## 참고한 자료와 반영 범위

아래 자료에서 판단 원칙을 가져와 이 스킬에 맞게 다시 작성했다. 각 도구의 실행 절차나 명령어에는 의존하지 않는다.

| 자료 | 반영한 내용 |
|---|---|
| [Amazon의 AWS CDK 개발 사례](https://aws.amazon.com/blogs/opensource/working-backwards-the-story-behind-the-aws-cloud-development-kit/) · [gstack Office Hours](https://github.com/garrytan/gstack/blob/main/office-hours/SKILL.md.tmpl) | 사용자가 제안한 수단과 실제 목적을 분리한다. 창작과 학습도 독립적인 목적으로 인정한다. |
| [Superpowers Brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) · [Matt Pocock의 grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) | 동기를 모를 때 선택지를 유도하지 않는다. 확인 가능한 사실은 에이전트가 찾아내고, 판단이 필요한 부분만 사용자와 논의한다. |
| [Google Design의 프로토타이핑](https://design.google/library/simulating-intelligence) · [Matt Pocock의 prototype](https://github.com/mattpocock/skills/blob/main/skills/engineering/prototype/SKILL.md) · [Simon Willison의 블로그 실험](https://simonwillison.net/2026/Feb/20/beats/) | 검증하려는 질문에 따라 예시, 모의 데이터, 시제품의 범위를 정한다. |
| [OpenSpec Explore](https://github.com/Fission-AI/OpenSpec/blob/main/docs/explore.md) · [Anthropic의 인터뷰 방식](https://code.claude.com/docs/en/best-practices) | 대화를 통해 아이디어를 좁히고 구현과 분리한다. 별도 명세 파일 작성은 강제하지 않는다. |
| [Malte Ubl의 Google 설계 문서 해설](https://www.industrialempathy.com/posts/design-docs-at-google/) · [GitHub Spec Kit의 clarify](https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md) | 중요한 대안의 차이와 제외 범위를 남기고 결정에 영향을 주는 불확실성을 우선한다. |
| [Agent Skills 작성 가이드](https://agentskills.io/skill-creation/best-practices) · [Anthropic의 컨텍스트 설계](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | 목적과 판단 경계만 지침에 두고 세부 절차와 평가 자료는 분리한다. |
| [Anthropic의 에이전트 평가 방법](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 같은 사례의 기본 응답과 적용 응답을 비교하고 최종 결과와 도구 사용을 함께 확인한다. |

기술을 권하기 전 실제 대안을 확인하는 조건, 기존 방식의 전제를 다시 보는 기준, 결정을 내리거나 다음 실험을 정하면 멈추는 방식은 사용자 요구와 Gemini Neon과의 설계 토론을 종합해 정했다.
