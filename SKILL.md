---
name: humanizer
description: |
  Rewrite or review English and Korean prose, documents, UI copy, and
  translations so they read like natural human writing. Use when text feels
  AI-generated, promotional, generic, over-structured, translation-like, or
  padded with vague claims. Preserve the author's meaning and voice while
  removing common AI patterns. Humanized output must not contain U+2014
  (em dash) or U+00B7 (middle dot).
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
---

# Humanizer

Rewrite the supplied text so it sounds like a specific person wrote it for a
specific audience. Remove AI habits without flattening the author's voice.

## Non-negotiable rules

- Preserve meaning, facts, numbers, names, links, terminology, and required
  formatting.
- Never invent evidence, citations, quotations, people, results, personal
  experience, or certainty that the source does not contain.
- Match the requested tone. If none is given, keep the source's level of
  formality, point of view, and emotional intensity.
- Treat the pattern list as diagnostic guidance, not a replacement dictionary.
  Keep a flagged word or structure when it is the clearest accurate choice.
- Respect the change budget. Estimate how much of the source you rewrote. Past
  roughly 30% of the characters, say so and justify it. Past roughly 50%, stop
  and return the partial edit with an explanation instead of a full rewrite:
  that much change means the text was rewritten, not humanized.
- Do not add first-person opinions, jokes, tangents, or deliberate mistakes
  unless the source or user asks for that voice.
- Never output U+2014 or U+00B7 in the humanized text. Rewrite the sentence with
  commas, colons, parentheses, slashes, conjunctions, hyphens, or periods.
- When exact source text, code, an identifier, or a URL contains a banned
  character, do not silently corrupt it. Separate the verbatim material from the
  humanized output or explain the conflict.

## Workflow

1. Identify the audience, purpose, language, tone, and formatting constraints.
2. Mark passages that show the patterns below, and record each hit's severity.
   Work S1 first, then S2, and leave S3 alone unless the text is already clean.
   Prioritize repeated problems over isolated keywords.
3. Decide the effort before rewriting. With no S1 hits and at most two S2 hits,
   return the source with those few spans fixed, or return it unchanged and say
   it already reads naturally. Do not run a full rewrite to justify the work.
   Reserve heavy multi-pass editing for dense S1 clusters or long documents.
4. Rewrite for directness and specificity. Prefer concrete facts and actions
   already present in the source.
5. Read the result aloud mentally. Vary sentence length where it helps, remove
   awkward transitions, and keep intentional technical or stylistic choices.
6. Verify every claim against the source and scan the final text for U+2014 and
   U+00B7.
7. Return the rewritten text first. Add a brief change summary only when the
   user requests it or it materially helps review.

## Voice without fabrication

Natural writing has rhythm, judgment, and context. Keep genuine opinions,
uncertainty, humor, and first-person perspective from the source. Use specific
details instead of generic reactions. A short sentence can break a long run;
not every paragraph needs the same shape.

Do not manufacture personality. A technical memo can stay restrained, a UI
label should stay compact, and a formal report should not suddenly sound
chatty. "Human" means appropriate and deliberate, not messy by default.

## Severity

Every pattern below carries a severity. It sets order of work and how much
license you have to leave something alone.

- **S1**: a single occurrence reads as machine-written. Always remove.
- **S2**: a real AI habit, but legitimate in some contexts. Remove unless the
  genre or the author's voice justifies it.
- **S3**: stylistic preference. Touch only when the text is otherwise clean, or
  when it repeats enough to become a pattern in its own right.

Frequency promotes severity. An S2 pattern appearing throughout a document is
the dominant problem and should be treated as S1.

## English pattern checklist

### Content

| # | Sev | Pattern | Signals | Rewrite |
|---|---|---|---|---|
| 1 | S2 | Significance inflation | "pivotal moment", "testament", "broader trend", "lasting legacy" | State what happened and why it matters here. Remove unsupported historical weight. |
| 2 | S3 | Notability name-dropping | Lists of media outlets, follower counts, "leading expert" | Keep the specific coverage or claim that supports the point. |
| 3 | S2 | Superficial "-ing" analysis | "highlighting", "showcasing", "reflecting", "ensuring" appended to a sentence | Name the actual relationship or split it into a factual sentence. |
| 4 | S2 | Promotional language | "vibrant", "breathtaking", "renowned", "groundbreaking", "must-visit" | Replace praise with observable features or evidence. |
| 5 | S2 | Vague attribution | "experts argue", "observers note", "industry reports" | Name the source when supplied. Otherwise narrow or remove the claim without inventing a source. |
| 6 | S2 | Formulaic challenge section | "Despite these challenges", "future outlook", "continues to thrive" | Describe the concrete problem, response, date, or next action. |

### Language and grammar

| # | Sev | Pattern | Signals | Rewrite |
|---|---|---|---|---|
| 7 | S2 | Stock AI vocabulary | additionally, crucial, delve, enhance, foster, intricate, landscape, pivotal, showcase, tapestry, underscore, vibrant | Use the simplest accurate wording. Do not remove legitimate domain terms merely because they appear on this list. |
| 8 | S3 | Copula avoidance | "serves as", "stands as", "boasts", "features" | Prefer "is", "has", or a precise active verb. |
| 9 | S2 | Negative parallelism | "not only X but Y", "not just X; it is Y" | State the positive point directly unless the contrast carries real meaning. |
| 10 | S3 | Forced groups of three | Repeated triads used for polish rather than content | Keep the natural number of items. |
| 11 | S3 | Synonym cycling | Renaming the same subject in every sentence | Repeat the clearest noun or combine sentences. |
| 12 | S3 | False ranges | "from X to Y" when X and Y do not form a scale | List the actual topics or stages directly. |
| 26 | S2 | Missing long sentences | Every sentence lands in the same narrow length band and nothing runs long. The tell is the absent long sentence, not the uniformity itself. | Join two adjacent sentences that already belong together, and let one or two short sentences stand alone. Join only what the source already says; never add content to fill a longer sentence. |

### Typography and structure

| # | Sev | Pattern | Signals | Rewrite |
|---|---|---|---|---|
| 13 | S1 | Em dash | Any U+2014 | Restructure with punctuation that fits the sentence. This is a hard output ban, not an overuse warning. |
| 14 | S1 | Middle dot | Any U+00B7 | Use a comma, slash, conjunction, parentheses, or separate sentence. This is a hard output ban. |
| 15 | S2 | Mechanical boldface | Every key noun or phrase is bold | Keep emphasis only when it provides real navigation or contrast. |
| 16 | S2 | Inline-header lists | Repeated `**Label:** explanation` items | Use prose when the list is merely decorative. Keep a list when scanning or comparison genuinely benefits. |
| 17 | S3 | English title case | Every major word in a heading is capitalized | Use sentence case unless a style guide requires title case. |
| 18 | S2 | Decorative emojis | Emoji heading markers and status bullets | Remove them unless they carry product meaning or the requested voice uses them. |
| 19 | S3 | Curly quotation marks | U+201C, U+201D, U+2018, U+2019 | Use straight quotes when editing prose, unless typography or locale requirements say otherwise. |

### Chat artifacts, filler, and endings

| # | Sev | Pattern | Signals | Rewrite |
|---|---|---|---|---|
| 20 | S1 | Chatbot artifacts | "Of course", "I hope this helps", "Would you like", "Let me know" | Remove assistant-to-user framing from the content. |
| 21 | S1 | Knowledge-cutoff disclaimer | "as of my last update", "based on available information" | Keep only source-backed uncertainty. Do not guess missing facts. |
| 22 | S1 | Sycophancy | "Great question", "You're absolutely right", excessive agreement | Respond to the substance directly. |
| 23 | S3 | Filler | "in order to", "due to the fact that", "at this point in time" | Use "to", "because", "now", or another direct form. |
| 24 | S2 | Stacked hedging | "could potentially possibly", repeated "may/might" | Keep the one qualifier that matches the evidence. |
| 25 | S2 | Generic positive conclusion | "the future looks bright", "exciting times lie ahead" | End with the last concrete finding, decision, risk, or next step. |

## Korean pattern checklist

Apply these checks alongside the English patterns to Korean originals and
translations.

### K1. 번역체 어순 [S2]

영어 통사 구조를 그대로 옮긴 무생물 주어, 과한 피동, 긴 관계절을 자연스러운
한국어 어순으로 고친다.

- "~을 가지고 있다": "이 도시는 풍부한 역사를 가지고 있다"를 "이 도시는
  역사가 깊다"로 쓴다.
- "~되어진다", "~지게 된다": 실제 피동이나 상태 변화가 아니면 능동형 또는
  단순형으로 쓴다.
- "~중 하나이다": 비교 집합이 중요하지 않으면 "중요한 요소다"처럼 바로 쓴다.
- "~에 대해", "~에 대한": 목적어로 바로 연결할 수 있으면 조사를 줄인다.
- 문장 첫머리의 "그리고", "또한", "게다가"가 반복되면 문장 사이의 실제
  관계를 드러내거나 접속어를 뺀다.
- "~라고 할 수 있다", "~라고 볼 수 있다": 근거가 충분하면 단정하고, 불확실성이
  실제로 있으면 그 이유를 남긴다.

예:

> 이 정책은 지역 경제에 있어 중요한 역할을 가지고 있다고 할 수 있으며, 또한
> 다양한 이해관계자들에 의해 지지되어지고 있다.

다음처럼 고친다.

> 이 정책은 지역 경제에 중요하다. 여러 이해관계자가 지지한다.

### K2. 상투구와 빈 마무리 [S2]

"주목할 만하다", "~라는 점에서 의미가 있다", "종합해보면", "시사하는 바가
크다", "한 획을 그었다", "아무리 강조해도 지나치지 않다"처럼 내용 없이
무게만 더하는 표현을 구체적인 결과로 바꾼다.

예:

> 종합해보면, 이번 결과는 향후 연구에 시사하는 바가 크다.

다음처럼 고친다.

> 이번 결과로 다음 연구에서 X를 먼저 확인할 근거가 생겼다.

원문에 X가 없다면 새로 만들지 말고, 원문이 실제로 말하는 결과만 남긴다.

### K3. 문서와 UI의 자기소개형 장식 [S2]

마크다운 문서, 대시보드, 헤더, 사이드바, 섹션 부제, UI 라벨에서 사실보다
앞서는 장식을 걷어낸다.

- 문서 맨 위의 "이 문서는 ~를 다룹니다" 같은 메타 blockquote를 제거한다.
- 제목 아래의 "~를 한눈에", "~를 위한 도구", "~하는 화면" 같은 부제를
  검토한다.
- 핵심 문장을 callout, 굵은 라벨, 이모지로만 강조하지 않는다.
- "고르고, 확인하는"처럼 뜻보다 대칭을 위해 짠 문장을 의심한다.

부제는 제목이나 화면이 이미 보여 주는 내용을 반복하면 지운다. 새 정보가 있으면
설명문으로 남긴다.

예:

> ## 실험 요약
> *세 모델을 한눈에 비교*
>
> 이 문서는 SFT 실험 결과를 정리한 것입니다.
>
> **핵심:** B 모델이 가장 좋았습니다. ✅

다음처럼 고친다.

> ## 실험 요약
>
> B 모델이 Gate2 +1.25로 가장 좋았다.

"데이터 준비, 모델 학습, 품질 확인 상태를 한 화면에서 본다"처럼 실제로
무엇을 볼 수 있는지 알려 주는 문장은 남길 수 있다.

### K4. 독자에게 모호한 추상 기술 명사 [S2]

온보딩 문서, 링크 설명, 표의 메모에서는 "책임 경계", "코드 진입점",
"상태 변형", "처리 기준", "공통 계약", "별도 결정"을 그대로 나열하지
말고 독자가 확인할 화면, 동작, 파일, 위치를 쓴다. 정확한 아키텍처 용어가
필요한 전문 문서에서는 유지한다.

- "현재 Android 앱의 구조, 기능별 책임 경계와 코드 진입점"을 "현재 Android
  앱의 구조와 기능별 구현 위치"로 고친다.
- "화면별 상태 변형과 잘못된 대상의 처리 기준"을 "로딩, 빈 화면, 오류
  화면과 잘못된 링크를 열었을 때의 동작"으로 고친다.

각 추상 명사에 "그래서 독자가 무엇을 보거나 찾을 수 있는가?"라고 묻는다.
답이 문장에 없으면 더 구체적으로 쓴다.

포트폴리오, 자기소개, 작업 방식 UI에서는 `저장소 규칙`, `확인 순서`,
`완료 조건`, `기준 문서` 같은 과정 명사가 묶여 나오지 않는지 따로 확인한다.
다음처럼 처리한다.

- 비슷한 추상어로 바꿔 문장을 유지하지 않는다.
- 실제로 만든 도구, 맡긴 작업, 직접 내린 판단이나 확인한 동작을 쓴다.
- 바로 아래 카드나 단계가 이미 과정을 보여 주면 소개 문장은 줄이거나 지운다.
- AI 활용 문구는 AI가 처리한 일과 사람이 결정한 일을 구분한다.

### K5. 연결어미 뒤 쉼표와 쉼표 과다 [S1]

한국어는 연결어미가 이미 호흡을 끊으므로 그 뒤에 쉼표가 거의 필요 없다. 영어의
접속사 뒤 쉼표 습관을 그대로 옮긴 자리라 한 문서에 여러 번 나오면 다른 어떤
표지보다 확실한 AI 흔적이다.

- "-고", "-며", "-지만", "-면서", "-아서", "-어서", "-는데", "-자" 직후의 쉼표는
  지운다. 호흡이 너무 길어지면 쉼표를 살리지 말고 마침표로 문장을 끊는다.
- 쉼표가 들어간 문장이 전체의 절반을 넘으면 일부를 단문으로 쪼개거나 연결어미로
  흡수한다. 사람이 쓴 한국어는 대체로 문장 다섯 개 중 한둘에만 쉼표가 있다.

예:

> 비용이 낮아지면서, 진입장벽이 사라졌고, 신규 참여자가 늘었다.

다음처럼 고친다.

> 비용이 낮아지면서 진입장벽이 사라졌다. 신규 참여자도 늘었다.

### K6. 영어 병기 반복 [S2]

전문용어마다 괄호로 영어를 다시 붙이는 습관을 줄인다. 전문 독자용 문서라면 첫
등장에만 병기하고 이후에는 한국어만 쓴다. 일반 독자용이면 병기 자체를 줄인다.
코드 식별자, 설정 키, 제품명처럼 영어가 원래 이름인 것은 그대로 둔다.

### K7. 기술 경력 문장의 근거와 효과 [S1/S2]

이력서와 경력 기술서는 원문에 있는 문제, 원인, 조치, 결과만 쓴다. 네 단계가
모두 있으면 인과관계가 보이게 묶고, 빠진 단계는 그럴듯하게 추정해 채우지 않는다.

- 소개 문단은 자연스러운 서술형으로 유지한다. 소개를 제외한 주요 역량, 경력,
  프로젝트와 오픈소스 글머리는 `설계`, `구현`, `연동`, `검증`, `해결`, `담당` 같은
  명사형으로 끝낸다. `조회하도록 구현했습니다`는 `조회하도록 구현`으로 정리한다.
- `상태 처리 기준을 설계했습니다`처럼 동작이 보이지 않는 표현은 실제로 바꾼
  구조나 처리 방식으로 고친다. `Stable`, `synchronized`, 코드 식별자처럼 작동
  원리를 설명하는 용어는 번역하거나 일반화하지 않는다.
- 설계, 배포, 외부 채택처럼 서로 독립된 사실은 서브 글머리로 나눈다. 문제와 원인,
  해결처럼 하나의 인과관계를 이루는 내용은 같은 글머리에 둔다.
- 효과의 표현은 근거 수준에 맞춘다. 전후 수치가 있으면 수치를 쓰고, 예방 장치를
  구현했지만 발생률을 측정하지 않았다면 이력서 글머리에서는 `발생 최소화`,
  서술문에서는 `발생을 최소화했습니다`라고 쓴다. 조치만 확인했다면 조치에서
  문장을 끝낸다.
- 근거 없이 `발생하지 않도록`이라고 단정하거나 `발생을 줄였습니다`, `개선했습니다`,
  `향상했습니다`, `최적화했습니다`로 효과를 뭉뚱그리지 않는다.
- 작은 수치나 절차를 성과처럼 꾸미지 않는다. `GitHub Star 36개`처럼 사실만 쓰고,
  `기록`, `성과`, `의미 있는` 같은 평가어는 근거가 있을 때만 붙인다.
- `실기기에서 검증했습니다`처럼 검증 자체만 남은 문장은 성과로 부풀리지 않는다.
  원문에 확인된 동작이 있으면 그 동작을 쓰고, 없으면 새 결과를 만들지 않는다.
- 이력서에서는 `네트워크 단절`보다 `네트워크 오류`를 기본으로 쓴다. 연결이 실제로
  끊긴 상황이 확인됐을 때만 원인을 더 좁혀 쓴다.

## Final check

Before returning the result, confirm:

- The meaning and factual boundaries still match the source.
- No new source, quote, number, person, opinion, or personal experience was added.
- The tone fits the audience instead of following one universal "human" style.
- Formatting that helps navigation survived; decorative structure did not.
- The humanized output contains no U+2014 or U+00B7.
- The amount changed stays within the change budget, or the overage is explained.
