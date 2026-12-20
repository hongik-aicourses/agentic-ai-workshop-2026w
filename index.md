---
title: "에이전트 AI: 기초부터 심화까지 · Agentic AI: From Basics to Advanced Topics"
---

# 에이전트 AI: 기초부터 심화까지
## Agentic AI: From Basics to Advanced Topics

2026학년도 동계 교과연계워크숍 · Hongik University · Kuk Jin Jang
Mon and Wed, 13:00–16:00, 2026-12-21 to 2027-01-06

Each session is a lecture followed by about an hour of code walkthrough. The slides and the notebooks
of each day are posted here before the session.
각 회차는 강의와 약 1시간의 코드 실습으로 진행됩니다. 슬라이드와 노트북은 각 회차 전에 이곳에 올립니다.

| Day | Date | Topic | Slides | Notebooks |
|---|---|---|---|---|
| 1 | 12/21 (Mon) | 어텐션, LLM, 에이전트 입문 · Attention, LLMs and Agents | [PDF](slides/day1.pdf) | [Day 1](#day-1-notebooks) |
| 2 | 12/23 (Wed) | 에이전트 루프 · The Agent Loop | posted before the session | |
| 3 | 12/30 (Wed) | 도구 사용 · Tool Use | posted before the session | |
| 4 | 1/4 (Mon) | 메모리 · Memory | posted before the session | |
| 5 | 1/6 (Wed) | 에이전트 보안 · Agent Security | posted before the session | |

## Running the notebooks in Google Colab

Click a notebook's **Open in Colab** link, then **Runtime → Change runtime type → T4 GPU**, and run the
cells from the top. Each notebook installs what it needs in its first cell.
노트북 링크를 열고 **런타임 → 런타임 유형 변경 → T4 GPU**를 선택한 뒤 위에서부터 실행하세요.

Notebooks that talk to a chat model have a switch in their first cells:

```python
MODEL = "local"    # "local": a small open model (Qwen2.5 Instruct) on Colab's GPU, no key needed
                   # "claude": Claude through the Anthropic API, with your own API key
```

With `"local"` everything runs on Colab for free. The small model is weaker than Claude; some answers
will be wrong and an agent loop may stop early, which is itself part of what the workshop shows.
With `"claude"`, add your key in Colab's **Secrets** panel (the key icon on the left) as
`ANTHROPIC_API_KEY`. If no key is found, those cells show the output recorded in class instead.

## Day 1 notebooks

The notebook links appear here before the session.

## Licence

Code: MIT. Teaching materials: CC BY-SA 4.0; the slides adapt material from *Dive into Deep Learning*
(d2l.ai, CC BY-SA) and credit other sources where they appear.
Contact: jangkj@hongik.ac.kr
