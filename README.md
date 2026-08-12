# Humanizer

Humanizer rewrites English and Korean text so it reads naturally without
changing the author's meaning or inventing support. It is based in part on
[Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

The runtime prompt is `SKILL.md`. It covers 26 English writing patterns and seven
Korean-specific checks for translationese, empty stock phrases, decorative
document tone, abstract technical wording, comma habits carried over from
English, repeated English glosses, and evidence-based technical career writing.
Every pattern carries an S1/S2/S3 severity that sets the order of work.

## Installation

Clone the repository into the Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/blader/humanizer.git ~/.claude/skills/humanizer
```

To update only the skill prompt from an existing clone:

```bash
mkdir -p ~/.claude/skills/humanizer
cp SKILL.md ~/.claude/skills/humanizer/
```

## Usage

Invoke the skill, then provide the text:

```text
/humanizer

[text to rewrite]
```

You can also ask directly:

```text
Humanize this Korean product brief while keeping the formal tone: [text]
```

## What it checks

| Area | Patterns |
|---|---|
| Content | Inflated significance, media name-dropping, superficial "-ing" analysis, promotional claims, vague attribution, formulaic challenge sections |
| Language | Stock AI vocabulary, copula avoidance, negative parallelism, forced groups of three, synonym cycling, false ranges, missing long sentences |
| Typography and structure | U+2014, U+00B7, mechanical boldface, decorative inline-header lists, English title case, emojis, curly quotes |
| Chat artifacts and filler | Assistant framing, knowledge-cutoff disclaimers, sycophancy, filler, stacked hedging, generic conclusions |
| Korean | 번역체 어순, 상투구와 빈 마무리, 문서와 UI의 자기소개형 장식, 독자에게 모호한 추상 기술 명사, 연결어미 뒤 쉼표와 쉼표 과다, 영어 병기 반복, 기술 경력 문장의 근거와 효과 |

The U+2014 and U+00B7 rules are hard bans for humanized output. Other patterns
are contextual checks, not automatic word bans.

## Effort and change budget

Clean text is returned nearly untouched. With no S1 hits and at most two S2
hits, the skill fixes those spans and stops rather than running a full rewrite.
In the other direction it tracks how much of the source it changed: past roughly
30% it must justify the amount, and past roughly 50% it stops and hands back a
partial edit, because that much change means the text was rewritten instead of
humanized.

## Editing principles

- Preserve facts, names, numbers, terminology, links, and required formatting.
- Match the source's tone and point of view unless the user requests a change.
- Do not invent citations, quotes, people, results, or personal experience.
- Keep useful technical terms and scannable structure when they serve the reader.
- Return the rewritten text first. Explain changes only when useful or requested.

## Repository files

- `SKILL.md`: canonical skill definition and editing workflow
- `README.md`: installation, usage, and compact behavior overview
- `WARP.md`: repository maintenance notes

## Version history

- `2.5.0`: Added a Korean technical-career rule that preserves causal evidence, distinguishes measured results from verified prevention mechanisms, uses action-noun endings outside the introduction, and avoids inflated or abstract effect wording.
- `2.4.0`: Added S1/S2/S3 severity to every pattern, an effort gate that leaves clean text alone, a 30%/50% change budget, English pattern 26 (missing long sentences), and Korean K5-K6. Severity tiers, the change budget, and the routing idea are adapted from [im-not-ai](https://github.com/epoko77-ai/im-not-ai) (MIT).
- `2.3.0`: Consolidated the prompt, added no-fabrication guardrails, clarified contextual exceptions, and aligned English and Korean checks.
- `2.2.2`: Added the U+00B7 ban and Korean K1-K4 patterns, including document and UI tone.
- `2.1.1`: Fixed the curly quotation mark example.
- `2.1.0`: Added examples for the original 24 patterns.
- `2.0.0`: Rewrote the guide from the Wikipedia pattern catalog.
- `1.0.0`: Initial release.

## References

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)

## License

MIT
