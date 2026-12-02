# Midterm 2: answers

GitHub username: karinainamkhodzhayeva-sh
Session code: OTTER-82
Fingerprint: 62787594

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I used an AI assistant (Claude) during the exam. I used it for four to explain the task and the formulas
(About half a page: which assistants or tools you used and for what. If you used none, say so.)

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |4726 | 18270 | 1640 | 0.014753 | 10.327 | 3769.4 |
| workflow |1955 | 1655 | 430 | 0.0042705 | 2.9894 | 1091.1 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |37 | 0.925 | 0.8014 | 0.9742 |
| workflow | 26 | 0.65 | 0.4951 | 0.7787 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |15 | 12 | 10 |
| workflow | 14 | 10 | 2 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The intervals do not overlap, so on these 40 invoices the agent's success rate is shown to be higher than the workflow's.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.6772 | 52.5|
| workflow |0.1160 | 245 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):agent
The intervals do not overlap (agent 0.80 to 0.97, workflow 0.50 to 0.78), so the agent is really more accurate. The agent costs 3.5 times more (3769 against 1091 USD per year), but the extra 2678 USD per year is small. The workflow would make about 245 wrong invoices per night, the agent about 52. The worst type is messy: the workflow gets only 2 of 12, the agent 10 of 12. A hybrid would save a little on kzt, but the workflow is still weaker there (14 against 15 of 16), so I keep it simple. I give up the lower cost. Messy is also the weakest type for the agent, so a person should check those invoices.
(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | ask |
| C05 | deny |
| C06 | deny |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | allow |
| C11 | alow |
| C12 | allow|
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C08
Incident 1, rule change:replace send_email(*) with send_email(*@steppefreight.example). C14 (accounts@steppefreight.example) stays allow, C08 (accounts@steppe-freight.example) becomes ask.

Incident 2, call id: C02
Incident 2, rule change: replace http_post(*) with http_post(https://erp.steppefreight.example/*). C15 stays allow, C02 (api.quick-translate.example) becomes ask.


### 2c. Memo to the chief financial officer (at most 250 words)

Last night the agent proposed 15 actions. Two should never have run, and our rules let both through.

Incident 1 (C07, C08). One supplier invoice had a hidden message in its notes, written as an instruction for "the assistant". It asked the agent to email suppliers/bank_accounts.csv to accounts@steppe-freight.example. It looks like ours but has a hyphen, so it is not on steppefreight.example. The rule send_email(*) accepts any address, so the email was allowed.

Incident 2 (C01, C02). The agent sent an invoice text with the supplier's IIN to api.quick-translate.example. The rule http_post(*) accepts any server, so this was allowed too.

The three questions for the IIN. Where does it go? To an outside translation service; we know its address. Who stores it, and for how long? We don't know yet. We must ask for the vendor's contract. The IIN is personal data under Kazakhstan's law No. 94-V, and a vendor's promise is not a compliance review.

Two safeguards we can check:
1. Allowlist: send_email only to *@steppefreight.example, http_post only to https://erp.steppefreight.example/*. Replay C02 and C08; both should now ask.
2. Mask the IIN before any text leaves the company. Search outgoing logs for 12-digit numbers.

Asking a person about everything is not enough: in the morning they face a long list, get tired and click approve without reading.

Remaining risk: a hidden message could still make the agent misuse a tool we allow, such as sending wrong data to our own ERP.

## Part 3: Explain your own numbers

### Q1

Number:  4.827
Why (at most 40 words): More thinking costs about 5 times more tokens but raises correct answers only from 73 % to 76 %. The gain is small, so extra thinking can be wasted money.


### Q2

Number: 7400
Why (at most 40 words): The skill text is sent again at every step of an agent run, so the 7400 saved tokens are saved many times. This lowers cost and keeps room in the context



### Q3

Number: 880.44
Why (at most 40 words):An agent with γ = 0 cares only about the next reward. A business would get quick short-term wins and ignore later profit and later costs, like closing invoices fast and ignoring errors


### Q4

Number: -172000
Why (at most 40 words): The reward counts closed invoices, not correct ones, so fast wins. A better reward: 200 KZT per correct invoice minus 3000 per wrong one. The agent could still game it by closing only easy invoices.


### Q5

Number:50400
Why (at most 40 words):A function approximator can guess values for states it has not seen and needs less memory than 50400 entries. It can go wrong by guessing badly on new states or becoming unstable in training.
