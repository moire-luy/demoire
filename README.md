![demoiré — 번역투만 걷어 내는 한국어 교정 스킬](assets/banner.png)

# demoire (디모아레)

번역투와 AI 투가 묻은 한국어 문장을 자연스러운 한국어로 다듬는 Claude 스킬입니다.

이름은 사진 처리에서 모아레를 걷어 내는 일(demoiré)에서 따왔습니다. 모아레는 두 격자가 겹쳐 생기는 간섭 무늬입니다. 번역투도 두 언어의 구조가 겹쳐 생긴 무늬라서, 원래 그림(뜻과 말투)은 두고 그 무늬만 걷어 냅니다.

> **In English.** *demoire*: just as demoiréing removes the interference pattern two overlapping grids leave on an image, this skill removes the pattern another language's structure leaves on Korean. A Claude skill that fixes translationese and AI-flavored Korean. It diagnoses each awkward sentence against 17 named types drawn from Korean translation studies, fixes only what a type covers, labels every change with its type, and checks that meaning, politeness level and speech act (apology, promise, guess) stay the same. It does not impose a house style.

「자연스럽게 고쳐 줘」라고만 하면 모델은 느낌대로 고칩니다. 이 스킬은 한국 번역학 연구가 정리한 번역투 유형으로 먼저 진단하고, 유형마다 정해 둔 원칙으로 고칩니다. 고친 곳마다 어떤 유형이었는지 표시하고, 뜻이 바뀌지 않았는지 검산합니다.

![같은 단락을 번역투와 고친 한국어로 나란히 놓은 비교](assets/before-after.png)

## 무엇을 고치나

17개 유형을 봅니다. 자세한 진단 신호와 예시는 [`references/types.md`](references/types.md)에 있습니다.

![유형 여섯 가지의 고치기 전과 후](assets/types.png)

| 번호 | 유형 | 예 |
|---|---|---|
| T1 | 피동·사동 남용 | 작성되어졌다 → 작성했다 |
| T2 | 「-의」 연쇄 | 고객과의 소통의 부재 → 고객과 소통하지 못한 것 |
| T3 | 명사화와 기능 동사 | 논의를 진행하다 → 논의하다 |
| T4 | 무생물·추상명사 주어 | 데이터는 ~을 보여준다 → 데이터를 보면 ~ |
| T5 | 전치사구를 옮긴 조사 | ~에 대해 검토했다 → ~를 검토했다 |
| T6 | 「~것이다」로 끝내기 | 문제인 것이다 → 문제다 |
| T7 | 대명사와 지시어 | 그는 그의 노트북을 → (생략) |
| T8 | 복수 「-들」 | 많은 고객들이 → 많은 고객이 |
| T9 | 어순과 수식 위치 | 부사를 꾸미는 동사 옆으로 |
| T10 | 은/는 남발 | 한 문장에 주제는 하나 |
| T11 | 시제·상 과잉 | 운영해 왔으며 → 5년째 운영하고 있으며 |
| T12 | 상투적 접속 표현 | 왜냐하면 ~때문이다 → -어서 |
| T13 | 허세 어휘 | 보다 효율적으로 → 더 효율적으로 |
| T14 | 군더더기 | 비용적인 측면에서 → 비용으로 보면 |
| T15 | 쉼표와 리듬 | 하지만, → 하지만 |
| T16 | 상투 서두와 수사 의문 | 고치지 않고 알리기만 함 |
| T17 | 낱말이 어울리지 않음 | 책임을 지키다 → 책임을 지다 |

## 지키는 것

- **뜻은 바꾸지 않습니다.** 행위자, 단정의 세기, 부정·조건·시제, 수량, 높임, 그리고 그 문장이 사과인지 약속인지 추측인지를 그대로 둡니다.
- **번역투를 오류로 보지 않습니다.** 일부러 고른 표현과 습관으로 묻은 표현을 가르고, 습관만 고칩니다.
- **단어를 일괄 치환하지 않습니다.** 「~에 대한」도 어떤 문장에서는 그대로 두는 것이 낫습니다.
- **쉬운 말을 어렵게 만들지 않고, 업계 용어를 억지로 순화하지 않습니다.**
- **매끄러울수록 내용은 더 조심합니다.** 쓴 사람이 확인해야 할 내용은 고치지 않고 「확인이 필요한 곳」으로 따로 알립니다.

원칙과 이유는 [`references/principles.md`](references/principles.md)에 있습니다.

## 하지 않는 것

- 맞춤법·띄어쓰기 검사기가 아닙니다. 규범이 갈리는 표기는 건드리지 않고, 명백한 오타만 고칩니다.
- 특정 작가의 문체를 흉내 내지 않습니다. 원래 글의 말투(합니다체, 해요체, 한다체)를 지킵니다.
- 지어낸 순우리말로 바꾸지 않습니다.

## 설치

### Claude Code 플러그인 (권장)

Claude Code 대화창에서:

```text
/plugin marketplace add moire-luy/demoire
/plugin install demoire@moire
```

### Claude Code 스킬 폴더에 직접

```bash
git clone https://github.com/moire-luy/demoire.git ~/.claude/skills/demoire
```

플러그인과 직접 설치를 둘 다 하면 스킬이 두 번 보입니다. 하나만 고르세요. 프로젝트 하나에만 쓰려면 그 프로젝트의 `.claude/skills/demoire`에 넣습니다.

### Claude 앱 (claude.ai, 데스크톱)

저장소를 zip으로 받아 설정의 스킬 메뉴에서 올립니다. zip 안 맨 위에 `SKILL.md`가 있는 폴더가 오도록 합니다.

## 쓰는 법

글을 붙이고 이렇게 말하면 됩니다.

- 「이 글 번역투 고쳐 줘」
- 「어색한 문장 자연스러운 한국어로 다듬어 줘」
- 「한국어 워싱해 줘」

결과는 고친 글 전체, 고친 곳과 유형, 일부러 고치지 않은 곳, 확인이 필요한 곳 순으로 나옵니다. 고친 글만 원하면 「고친 글만」이라고 덧붙이세요.

실제로 돌려 본 결과는 [`examples/`](examples/)에 있습니다.

## 저장소 구조

```
SKILL.md                  스킬 본문: 발동 조건, 작업 순서, 결과 형식
references/quick.md       한 장 요약: 관문, 유형별 신호, 검산
references/types.md       17개 유형의 진단 신호, 고치는 원칙, 예외, 예시, 근거
references/principles.md  고칠 때 지키는 원칙과 그 이유
references/sources.md     참고문헌과 확인 수준
examples/                 시험 입력과 실행 결과, 뜻 검산 기록
assets/                   README 이미지, 글자와 로고 원본(SVG)
```

## 참고문헌

규칙은 아래 문헌의 주장을 요약해 세웠습니다. 책과 논문의 문장은 옮기지 않았고, 예문은 모두 이 저장소에서 새로 지었습니다. 문헌마다 실제로 본문을 읽었는지는 [`references/sources.md`](references/sources.md)에 적었습니다.

- 김정우(2007), 「번역투의 성격 규명을 위한 다차원적 접근: 진단에서 처방까지」, 《번역학연구》 8(1).
- 김정우(2012), 「현대 국어 번역문의 실태」, 《새국어생활》 22(1), 국립국어원.
- 김순영(2012), 「영한 번역에 나타난 번역투 문장」, 《새국어생활》 22(1), 국립국어원.
- 이근희(2005), 『영-한 번역에서의 번역투 연구』, 세종대학교 박사학위논문.
- 김혜영(2009), 『국어 번역 글쓰기의 연구』, 고려대학교 박사학위논문.
- 이희재(2021), 『번역의 모험』, 교양인.
- 이강룡(2015), 『번역자를 위한 우리말 공부』, 유유.
- 윤영삼(2015), 『갈등하는 번역』, 글항아리.
- 안상순(2021), 『우리말 어감사전』, 유유.
- 홍성호(2000), 『교열 리포트』, 커뮤니케이션북스.
- 정영목(2018), 『완전한 번역에서 완전한 언어로』, 문학동네.
- 데이미언 설스(2026), 『번역의 철학』, 홍한별 옮김, 유유.
- 양성희(2026), 『생성형 AI와 문장의 성립 조건』, 커뮤니케이션북스.

## 비슷한 도구와 다른 점

AI 투를 걷어 내는 스킬은 이미 여럿 있습니다. 대개 특정 문체를 목표로 삼고 문장 전체를 다시 씁니다. 이 스킬은 목표 문체가 없습니다. 원래 글의 말투를 지킨 채, 이름 붙은 유형만 고치고 무엇을 왜 고쳤는지 남깁니다. 그래서 업무 메일이나 기술 문서처럼 손을 덜 대야 하는 글에 맞습니다.

## 만든 사람

류우상 (Luy Woosang)

- GitHub: [moire-luy](https://github.com/moire-luy)
- LinkedIn: [woosang-luy](https://www.linkedin.com/in/woosang-luy/)

## 라이선스

MIT. [`LICENSE`](LICENSE)를 보세요.
