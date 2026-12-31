# 15 Impossible Finance Problems
### Fifteen problems and a capstone — a journey from rules to agentic systems

**Alejandro Reynoso** · December 2026

> What can a rule, a reader and a swarm each see that the others cannot?

Finance is full of problems in which the difficulty is not the arithmetic. The decisive evidence may be scattered across contracts, balance sheets, private messages, institutional incentives or the behavior of other participants. More computing power alone does not resolve these challenges.

This collection is an experimental course on the frontier between conventional quantitative finance, language models and agentic systems. It is not a demonstration that AI is necessarily superior to conventional methods. It asks when different architectures add value, when their errors become correlated, and when intelligent individual behavior creates a harmful collective outcome.

The journey consists of **15 financial problems and a 16th laboratory, the integrative capstone**.

## Start here — the umbrella

Read the welcome monograph before starting the laboratories. It introduces the financial problems in accessible language, explains the experimental design, distinguishes established findings from open questions and provides a prediction sheet for the remaining experiments.

[![Course map: What can a rule, a reader and a swarm see?](overview/00_welcome_umbrella_infographic.png)](overview/00_welcome_umbrella_infographic.png)

| Resource | Link |
|---|---|
| Welcome reading: *Fifteen Impossible Problems and a Capstone — A Welcome to the Journey* | [Read the monograph (PDF)](overview/00_welcome_umbrella_monograph.pdf) |
| Course overview presentation | [Open the deck (PDF)](overview/00_welcome_umbrella_deck.pdf) |
| Visual map of the journey | [View the infographic (PNG)](overview/00_welcome_umbrella_infographic.png) |
| Welcome monograph — LaTeX source bundle | [Download ZIP](overview/00_welcome_umbrella_monograph_latex.zip) |
| Welcome presentation — LaTeX source bundle | [Download ZIP](overview/00_welcome_umbrella_deck_latex.zip) |

### Instructional audio — course umbrella

| English | Español |
|---|---|
| [Can AI Solve 15 Impossible Finance Problems?](https://drive.google.com/file/d/1tVVm7T7qJ5xxSEl3Z5DLkMupt3uaXd4n/view?usp=drivesdk) | [Límites de la IA en finanzas](https://drive.google.com/file/d/1WtHcN7CFjmzwybTpbt-nVOSTnQuU0EeC/view?usp=drivesdk) |

Audio classes are hosted in Google Drive rather than GitHub because of their file sizes. The laboratory tables below link directly to the English and Spanish recordings for every laboratory and the capstone.

## Three travelers, one experiment

| Architecture | What it does | What we want to discover |
|---|---|---|
| **The rule — no LLM** | Uses conventional algorithms, statistical methods, optimization or simulation. | How far can explicit rules and computation take us? |
| **The reader — one LLM** | A language model interprets the case and produces an answer independently. | Can semantic understanding bridge the gap between documents and computation? |
| **The swarm — multiple agents** | Agents read, exchange evidence, challenge proposals, and in some laboratories maintain memory and adapt. | Does interaction create additional intelligence, or merely more cost, agreement and correlated error? |

An **endogenous agentic system** is a team whose ideas, trust or roles evolve in response to its own results. The laboratories also examine simpler alternatives, such as repeated independent readings with aggregation, as controls against which the swarm must justify its complexity.

The experiments use synthetic environments with known ground truth, questions specified before evaluation, and an external fixed judge that the agents cannot influence. Where applicable, both missed problems and false accusations are measured. The emphasis is on auditable evidence, economic outcomes and comparison with credible non-LLM baselines.

## Part I — Swarms that investigate

*Labs 01–06: The truth is hidden in documents and data.*

The first six laboratories examine how models connect dispersed facts, interpret contracts and reconstruct financial structures. They distinguish semantic understanding from numerical computation, and test whether apparent precision conceals an incorrect interpretation.

| Lab | Financial challenge | Experiment | Academic reading | Visual guide | Discussion | Presentation | Audio class — English | Clase en español |
|:---:|---|---|---|---|---|---|---|---|
| 01 | **Alpha Discovery** — Is this trading idea real, or just lucky? | [Notebook](notebooks/01_alpha_discovery_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/01_alpha_discovery_claude.ipynb) | [Monograph](monographs/01_alpha_discovery_monograph.pdf) | [Infographic](infographics/01_alpha_discovery_infographic.png) | [Q&A](question_answer/01_alpha_discovery_qa.pdf) | [Deck](decks/deck_lab_01.pdf) | [Listen (EN)](https://drive.google.com/file/d/1uwFBKVqBmXBU6JZOw-XK6bDgT1lFlhYn/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1IOzUxK8cyLPhX3cBAIYBzmzCGPFGqODI/view?usp=drivesdk) |
| 02 | **Exotic Term Sheets** — Can AI turn a contract into the right program? | [Notebook](notebooks/02_exotic_term_sheets_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/02_exotic_term_sheets_claude.ipynb) | [Monograph](monographs/02_exotic_term_sheets_monograph.pdf) | [Infographic](infographics/02_exotic_term_sheets_infographic.png) | [Q&A](question_answer/02_exotic_term_sheets_qa.pdf) | [Deck](decks/deck_lab_02.pdf) | [Listen (EN)](https://drive.google.com/file/d/1tVginLYGyjecislaO2jVaJhkADhA5AFZ/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1lYcmkvTt4X90AxhusVmVV0cZTdZMFr7g/view?usp=drivesdk) |
| 03 | **Forensic Accounting** — Can AI find the lie that balances? | [Notebook](notebooks/03_forensic_accounting_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/03_forensic_accounting_claude.ipynb) | [Monograph](monographs/03_forensic_accounting_monograph.pdf) | [Infographic](infographics/03_forensic_accounting_infographic.png) | [Q&A](question_answer/03_forensic_accounting_qa.pdf) | [Deck](decks/deck_lab_03.pdf) | [Listen (EN)](https://drive.google.com/file/d/1ydb95sUz5rpBKZoCvxxJ-NZsx5cRS0gN/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1s9LwksMgEjBpHIQHjnl0TCEb0ywzvYjl/view?usp=drivesdk) |
| 04 | **Covenant Loopholes** — Can AI find the door that nobody meant to leave open? | [Notebook](notebooks/04_covenant_loopholes_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/04_covenant_loopholes_claude.ipynb) | [Monograph](monographs/04_covenant_loopholes_monograph.pdf) | [Infographic](infographics/04_covenant_loopholes_infographic.png) | [Q&A](question_answer/04_covenant_loopholes_qa.pdf) | [Deck](decks/deck_lab_04.pdf) | [Listen (EN)](https://drive.google.com/file/d/1kddVPbr6L84Fu8LgTkpvz97uS2gukmEQ/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1ZrE5oEZmfCaZ7g4ElOG5PIDtGe_d5CPo/view?usp=drivesdk) |
| 05 | **Hidden Contagion** — Which bank falls next, and who can see it coming? | [Notebook](notebooks/05_hidden_contagion_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/05_hidden_contagion_claude.ipynb) | [Monograph](monographs/05_hidden_contagion_monograph.pdf) | [Infographic](infographics/05_hidden_contagion_infographic.png) | [Q&A](question_answer/05_hidden_contagion_qa.pdf) | [Deck](decks/deck_lab_05.pdf) | [Listen (EN)](https://drive.google.com/file/d/1TACVGy6tmVgKLctJwJ1TO2WeQyzZCXzD/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1vpEacWveSEKEEfgCW7jdU9wOh0vcXOX0/view?usp=drivesdk) |
| 06 | **DeFi Red Team** — When every part passed its test, why did the system break? | [Notebook](notebooks/06_defi_red_team_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/06_defi_red_team_claude.ipynb) | [Monograph](monographs/06_defi_red_team_monograph.pdf) | [Infographic](infographics/06_defi_red_team_infographic.png) | [Q&A](question_answer/06_defi_red_team_qa.pdf) | [Deck](decks/deck_lab_06.pdf) | [Listen (EN)](https://drive.google.com/file/d/1m5jQ1i3AztfRXnebeMaPNNNwihteit9l/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1VgyYjEuuafQpU1ePjOP7k8LVQsPnRUDF/view?usp=drivesdk) |

## Part II — Swarms that interact

*Labs 07–11: The truth depends on what others know and do.*

The second group introduces distributed information, strategic incentives and collective behavior. The architecture of communication can change economic outcomes: voting, negotiation, evidence sharing and mediation are not equivalent mechanisms.

| Lab | Financial challenge | Experiment | Academic reading | Visual guide | Discussion | Presentation | Audio class — English | Clase en español |
|:---:|---|---|---|---|---|---|---|---|
| 07 | **Investment Committee** — Do AI committees pool facts, or herd? | [Notebook](notebooks/07_investment_committee_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/07_investment_committee_claude.ipynb) | [Monograph](monographs/07_investment_committee_monograph.pdf) | [Infographic](infographics/07_investment_committee_infographic.png) | [Q&A](question_answer/07_investment_committee_qa.pdf) | [Deck](decks/deck_lab_07.pdf) | [Listen (EN)](https://drive.google.com/file/d/1eeFz1o-KweI-V1kWsn_V6Sakh7ilIIqp/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1IoR19cyTAe5khPWsneExa1W9FOj58WrW/view?usp=drivesdk) |
| 08 | **Rumors and Bank Runs** — Does talk stop bank runs, or start them? | [Notebook](notebooks/08_bank_runs_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/08_bank_runs_claude.ipynb) | [Monograph](monographs/08_bank_runs_monograph.pdf) | [Infographic](infographics/08_bank_runs_infographic.png) | [Q&A](question_answer/08_bank_runs_qa.pdf) | [Deck](decks/deck_lab_08.pdf) | [Listen (EN)](https://drive.google.com/file/d/1jMRQjetQSIPacufP4sRpqzjsIwLqD3s3/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1WZ7w3TA7VzpHAqveinVROpqSu4fu-I6I/view?usp=drivesdk) |
| 09 | **AI Collusion** — Can AI dealers collude without a word? | [Notebook](notebooks/09_ai_collusion_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/09_ai_collusion_claude.ipynb) | [Monograph](monographs/09_ai_collusion_monograph.pdf) | [Infographic](infographics/09_ai_collusion_infographic.png) | [Q&A](question_answer/09_ai_collusion_qa.pdf) | [Deck](decks/deck_lab_09.pdf) | [Listen (EN)](https://drive.google.com/file/d/1uO9Zv8D9PCHJ0hhvBcZCAzgY4_p6J4s9/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1zXT0vBIxEmv8C6d_aakPSqyIhAoEJ17G/view?usp=drivesdk) |
| 10 | **M&A Negotiation** — Can AI agents find the deal that nobody sees? | [Notebook](notebooks/10_ma_negotiation_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/10_ma_negotiation_claude.ipynb) | [Monograph](monographs/10_ma_negotiation_monograph.pdf) | [Infographic](infographics/10_ma_negotiation_infographic.png) | [Q&A](question_answer/10_ma_negotiation_qa.pdf) | [Deck](decks/deck_lab_10.pdf) | [Listen (EN)](https://drive.google.com/file/d/1P7v1TmL06O5rKFsvdmENHvNFbJroLauu/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1-HF4_vAGXK0sA-55aD9ZJ7uKFNzjCtXA/view?usp=drivesdk) |
| 11 | **Debt Restructuring** — Can AI creditors save a company together? | [Notebook](notebooks/11_debt_restructuring_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/11_debt_restructuring_claude.ipynb) | [Monograph](monographs/11_debt_restructuring_monograph.pdf) | [Infographic](infographics/11_debt_restructuring_infographic.png) | [Q&A](question_answer/11_debt_restructuring_qa.pdf) | [Deck](decks/deck_lab_11.pdf) | [Listen (EN)](https://drive.google.com/file/d/14rElC1iI0ltlaKVx56gaf5t7x9J7xebH/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1rkuhDs9U1RsfJsQpE-A2Lo0EtY7Gp4uC/view?usp=drivesdk) |

## Part III — Agents that adapt

*Labs 12–15: The truth arrives late, or never.*

The third group explores changing information quality, biased sources, sequential inquiry and learning under incomplete feedback. Memory can enhance judgment, but can also preserve mistakes or make a system vulnerable to changes in its environment.

| Lab | Financial challenge | Experiment | Academic reading | Visual guide | Discussion | Presentation | Audio class — English | Clase en español |
|:---:|---|---|---|---|---|---|---|---|
| 12 | **Narrative Regimes** — Can AI name the storm before the official date? | [Notebook](notebooks/12_narrative_regimes_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/12_narrative_regimes_claude.ipynb) | [Monograph](monographs/12_narrative_regimes_monograph.pdf) | [Infographic](infographics/12_narrative_regimes_infographic.png) | [Q&A](question_answer/12_narrative_regimes_qa.pdf) | [Deck](decks/deck_lab_12.pdf) | [Listen (EN)](https://drive.google.com/file/d/1aQlx72aPcOcofJpEgucOQ94PTjDdaf-P/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1VDHuxu_NZIEeYRVGnVjR4I2KuvxyeTr1/view?usp=drivesdk) |
| 13 | **Private Valuation** — Can AI learn which biased source to trust? | [Notebook](notebooks/13_private_valuation_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/13_private_valuation_claude.ipynb) | [Monograph](monographs/13_private_valuation_monograph.pdf) | [Infographic](infographics/13_private_valuation_infographic.png) | [Q&A](question_answer/13_private_valuation_qa.pdf) | [Deck](decks/deck_lab_13.pdf) | [Listen (EN)](https://drive.google.com/file/d/1dRu32-_e0n3E71jh--5-8QxYVtq-RHOe/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1mmSN3n2MnYUztH9vKrR38Ip8tWR3qe-4/view?usp=drivesdk) |
| 14 | **Thin-File Credit** — Can AI choose the right next question? | [Notebook](notebooks/14_thin_file_credit_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/14_thin_file_credit_claude.ipynb) | [Monograph](monographs/14_thin_file_credit_monograph.pdf) | [Infographic](infographics/14_thin_file_credit_infographic.png) | [Q&A](question_answer/14_thin_file_credit_qa.pdf) | [Deck](decks/deck_lab_14.pdf) | [Listen (EN)](https://drive.google.com/file/d/18vWCN2yLEt1EtAq7HaXVo3P53RbRMcrb/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1lvkB9rlhsiLxekJwdOAE9JaWvZfvMbni/view?usp=drivesdk) |
| 15 | **Conflicted Advice** — Can AI spot the adviser who mis-sells? | [Notebook](notebooks/15_conflicted_advice_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/15_conflicted_advice_claude.ipynb) | [Monograph](monographs/15_conflicted_advice_monograph.pdf) | [Infographic](infographics/15_conflicted_advice_infographic.png) | [Q&A](question_answer/15_conflicted_advice_qa.pdf) | [Deck](decks/deck_lab_15.pdf) | [Listen (EN)](https://drive.google.com/file/d/1rBY1Mcp5sUn4JtjFqF8AtGJ8ER6EmLId/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1BJvVX1XCKlb40Lr8OodZWvXdpZsV9D6i/view?usp=drivesdk) |

## Capstone — The Last Weekend

*Lab 16: The truth moves when we act.*

Five banks may fail when markets reopen on Monday. The decision-maker must identify hidden losses, reconstruct exposures, compare resolution alternatives and anticipate depositor reactions under a limited rescue budget. An intervention that appears correct before it is announced may create fear elsewhere in the system.

This laboratory combines investigation, interaction and adaptation, and invites comparison of autonomous agents with a hybrid approach in which the language model interprets evidence and an explicit computational engine evaluates possible plans.

| Lab | Financial challenge | Experiment | Academic reading | Visual guide | Discussion | Presentation | Audio class — English | Clase en español |
|:---:|---|---|---|---|---|---|---|---|
| 16 | **Capstone: The Last Weekend** — Can AI rescue banks without spreading fear? | [Notebook](notebooks/16_last_weekend_claude.ipynb) · [Colab](https://colab.research.google.com/github/alexdibol/ai_impossible_finance/blob/main/notebooks/16_last_weekend_claude.ipynb) | [Monograph](monographs/16_last_weekend_monograph.pdf) | [Infographic](infographics/16_last_weekend_infographic.png) | [Q&A](question_answer/16_last_weekend_qa.pdf) | [Deck](decks/deck_lab_16.pdf) | [Listen (EN)](https://drive.google.com/file/d/1yL0qJCBpP8rrTwZbonv9zNiPNDB7Vgig/view?usp=drivesdk) | [Escuchar (ES)](https://drive.google.com/file/d/1vKAedn_cd4e6eFprN4Lh1pGSehr_3wR7/view?usp=drivesdk) |

## What the journey teaches so far

The welcome monograph dated December 30, 2026 reports four completed live LLM experiments (Labs 01–04), using Claude Haiku 5.5. The remaining twelve live experiments were still sealed at that date; their conventional baselines had been tested. The availability of a notebook does not imply that every live experiment has been completed.

| Laboratory | No LLM | One reader | Swarm without skeptic | Swarm with skeptic |
|---|---:|---:|---:|---:|
| Alpha Discovery | 0.67 | 0.42 | 0.56 | 0.55 |
| Exotic Term Sheets | 33% | 97% | 100% | 100% |
| Forensic Accounting | 47% | 94% | 97% | 89% |
| Covenant Loopholes | 50% | 81% | 97% | 81% |

Alpha Discovery measures the share of the true signal captured; the other three measure cases solved exactly. These are different metrics and should not be averaged into a single performance score.

Nine messages emerge from the opening reading:

1. The central difficulty is often connecting evidence rather than performing calculations.
2. Fixed rules can fail abruptly when the same facts are expressed differently.
3. A single reader can deliver a substantial gain on document-intensive tasks; brute force may be preferable on numerical ones.
4. Swarms must justify their complexity against independent repeated readings and other strong baselines.
5. Skepticism has costs: additional criticism can introduce errors as well as prevent them.
6. Agreement is not independent evidence.
7. Individually sound decisions can produce collectively damaging outcomes.
8. Systems that learn need an independent, stable evaluation mechanism.
9. Financial interventions also communicate information and can change the environment they are meant to improve.

These lessons are preliminary. The early experiments use one small model, modest synthetic samples and specific implementations. They do not establish universal rankings of AI architectures. In particular, the apparent adverse effect of the skeptic is a hypothesis observed after the results, not a confirmed general finding.

## How to use each laboratory

- **Monograph:** understand the financial problem, economic mechanisms, research literature, experimental design and limitations.
- **Infographic:** review the experiment, comparisons and principal insights visually.
- **Notebook:** inspect the implementation on GitHub or open it in Google Colab; follow the notebook's own model, dependency and credential instructions. Keep API credentials outside the repository.
- **Deck:** use the presentation for classroom discussion or structured review.
- **Questions and answers:** challenge the assumptions, interpret the evidence and identify unresolved issues.
- **Instructional audio:** listen to the available English or Spanish class directly in Google Drive, before or after the laboratory.

Before running a sealed experiment, record your predictions about the single reader, the best swarm and the value of a critic or mediator. Compare the actual results with those predictions rather than changing the standard afterwards.

## Browse the repository by resource type

| Directory | Contents |
|---|---|
| [overview/](overview/) | Course umbrella, including PDF, PNG and LaTeX sources |
| [notebooks/](notebooks/) | All 16 computational laboratories |
| [monographs/](monographs/) | All 16 laboratory monographs |
| [infographics/](infographics/) | All 16 laboratory infographics |
| [question_answer/](question_answer/) | All 16 laboratory Q&A documents |
| [decks/](decks/) | All 16 laboratory presentation PDFs |

The repository contains **80 laboratory resources and five umbrella resources**, supplemented by **34 instructional audio recordings hosted externally in Google Drive** (17 English and 17 Spanish). All 16 laboratories and the umbrella have direct links to both languages. No audio binaries are stored in GitHub.

## Academic references and responsible use

The [welcome monograph](overview/00_welcome_umbrella_monograph.pdf) contains introductory references for every problem and the study of agentic swarms. The individual laboratory monographs provide more extensive subject-specific references.

All experiments are educational and use synthetic data. They are not evidence of live trading profitability, a substitute for professional judgment, or investment, legal or regulatory advice. Results depend on the model, prompts, data-generating process and evaluation design. AI-generated outputs and code may contain errors and should be independently reviewed before use.

**Author:** Alejandro Reynoso

*The purpose of the journey is not to prove that agents are always better. It is to discover when rules, readers and swarms can complement one another — and to know how to tell when we are wrong.*
