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

In the order of the code walkthrough. 실습 순서대로입니다.

| # | Notebook | Runs on | Run it | Recorded, step by step |
|---|---|---|---|---|
| 1 | [Attention by hand](notebooks/day1/01_attention_by_hand.ipynb) | numpy only | [Open in Colab](https://colab.research.google.com/github/hongik-aicourses/agentic-ai-workshop-2026w/blob/main/notebooks/day1/01_attention_by_hand.ipynb) | [Step through](demos/day1/?demo=attention_by_hand) |
| 2 | [The next token](notebooks/day1/02_next_token.ipynb) | Qwen2.5-0.5B on the GPU | [Open in Colab](https://colab.research.google.com/github/hongik-aicourses/agentic-ai-workshop-2026w/blob/main/notebooks/day1/02_next_token.ipynb) | [Step through](demos/day1/?demo=next_token) |
| 3 | [Attention in a model](notebooks/day1/03_attention_in_a_model.ipynb) | Qwen2.5-0.5B on the GPU | [Open in Colab](https://colab.research.google.com/github/hongik-aicourses/agentic-ai-workshop-2026w/blob/main/notebooks/day1/03_attention_in_a_model.ipynb) | [Step through](demos/day1/?demo=attention_in_a_model) |
| 4 | [From a chat to an agent](notebooks/day1/04_chat_to_agent.ipynb) | MODEL switch: local Qwen2.5-3B or Claude | [Open in Colab](https://colab.research.google.com/github/hongik-aicourses/agentic-ai-workshop-2026w/blob/main/notebooks/day1/04_chat_to_agent.ipynb) | [Step through](demos/day1/?demo=chat_to_agent) |

*Step through* shows the same code with the output recorded for each step, in the browser, with nothing to install (space bar = next step). 녹화된 출력으로 한 단계씩 넘겨 볼 수 있습니다. To change the code or run it yourself, open it in Colab.

## Demos in the browser

Day 1. Nothing to install; they run in the browser. 설치 없이 브라우저에서 실행됩니다. The demos of the other days are posted with their slides.

| Demo | What it shows |
|---|---|
| [Day 1 step by step](demos/day1/) | the Day 1 notebooks step by step: the code and the recorded output of each step, the same code as the notebooks. Nothing runs here; settings such as the temperature can be set to values recorded in advance. To run or change the code, use the notebooks in Colab |
| [Attention pooling](demos/mlf/week11-attention/) | a query, keys and values; the weights of attention pooling |
| [Self-attention on a sentence](demos/mlf/week11-self-attention/) | self-attention on "the cat sat on the mat", two heads, with and without the mask |
| [Sampling](demos/mlf/week13-sampling/) | the decode loop of a character model, temperature, top-k and top-p |

The ML Foundations demonstrations are licensed CC BY-NC-SA 4.0 ([licence](demos/mlf/LICENSE)).

## Licence

Code: MIT. Teaching materials: CC BY-SA 4.0; the slides adapt material from *Dive into Deep Learning*
(d2l.ai, CC BY-SA) and credit other sources where they appear.
Contact: jangkj@hongik.ac.kr
