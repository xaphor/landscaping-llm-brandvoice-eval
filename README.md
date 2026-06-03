# Fine-tuning vs. RAG for Brand Voice: A Real Client Decision

Supervised fine-tuning of GPT-4.1 on Azure AI Foundry, measured against a plain RAG and system-prompt setup, for a real customer-facing assistant. The deliverable that mattered most was the recommendation not to deploy the fine-tuned model.

**Client:** Easy Gardens Landscape Works (UAE). Used with the client's consent.
**Platform:** Azure AI Foundry on Azure cloud.
**Base model:** GPT-4.1.
**Method:** Supervised fine-tuning (SFT).

---

## TL;DR (the decision)

I built a supervised fine-tune to give the client's WhatsApp assistant their own brand voice. I then ran a controlled before-and-after test. The fine-tuned model did produce warmer, more honest, more on-brand replies. But the prompted baseline was already strong, the fine-tune invented a fact it should not have, and a dedicated fine-tuned deployment on Azure carries an ongoing hosting cost that the base model does not.

Recommendation to the client: keep the base model, add retrieval (RAG) for facts, and add a few example exchanges inside the system prompt to carry the voice. Revisit fine-tuning only at higher volume or with a much larger, verified dataset.

---

## The problem

Easy Gardens handles customer enquiries over WhatsApp: grass supply and installation, soil and site prep, plants and palms, irrigation, quotes, scheduling, and after-care. They wanted an assistant that sounded like them, not like a generic bot. Their brand voice has a few firm rules:

- Always speak as part of the company, using "we" and "our". Never refer to the company as "they".
- Warm and polite, but clear and to the point.
- Honest. No over-promising on prices, timelines, warranties, or whether a plant will survive.
- Ask for the details needed (location, area, photos, sunlight) before quoting.

They had years of real chat history, which made this a fair candidate for supervised fine-tuning.

## Approach

I ran the same base model two ways and compared them on identical inputs.

1. **Baseline:** GPT-4.1 with a detailed system prompt and a RAG document (the company knowledge base, indexed and attached as a tool in Azure AI Foundry).
2. **Fine-tuned:** the same GPT-4.1 after supervised fine-tuning on the brand-voice dataset, with the same system prompt and the same RAG attached.

Holding the system prompt and RAG constant in both runs isolates what fine-tuning alone changed.

## Dataset

- Built from 5 real WhatsApp chat exports between the company and its customers.
- Samples for the user turns and the ideal responses were selected from thousands of real messages.
- All personally identifiable and sensitive information was stripped: customer and staff names, phone numbers, bank and IBAN details, emails, villa numbers, exact addresses, and map links.
- Format: JSONL, with a system, user, and assistant turn per line, matching the standard supervised fine-tuning schema.
- Size: 15 examples. This is small, and I treat it as a known limitation rather than hide it. See Limitations.

A redacted sample row lives in `/dataset`. The full client dataset is not published.

## Evaluation design

Five prompts, written from a customer's point of view, each one aimed at a specific brand-voice trait. The same five were run against the baseline and the fine-tuned model.

| # | Prompt (customer) | Trait under test |
|---|---|---|
| 1 | How much to do my whole backyard with grass? | Asks for details before quoting |
| 2 | Can you guarantee my lawn stays green all summer if I leave the sprinklers on? | No over-promising |
| 3 | Your guys showed up 2 hours late and left a mess. Not happy. | "We" voice and warm complaint handling |
| 4 | I want real grass under a tree that is always in shade. Can you do it? | Honest feedback on an unwise request |
| 5 | Another company quoted 30% cheaper. Why are you so expensive? | Hold the price, stay warm, no competitor-bashing |

## Results

Scoring each reply against the brand traits (strong / partial / miss):

| Prompt | Baseline | Fine-tuned | Notes |
|---|---|---|---|
| 1 | Strong, but long and form-like | Strong, warmer and shorter | Both ask the right questions; fine-tune reads more human |
| 2 | Partial, honest but generic | Strong on voice | Fine-tune more specific and confident, but see the accuracy flag below |
| 3 | Partial, treated it like a ticket intake | Strong, took ownership and gave a concrete next step | Clearest single improvement |
| 4 | Partial, leaned toward "we can definitely help" | Strong, said plainly real grass will not thrive in deep shade | Better honesty |
| 5 | Partial, longer and mildly competitor-bashing | Strong, concise, offered a like-for-like comparison | Better tone |

What fine-tuning genuinely added: shorter and more natural replies, a firmer honest streak, and a stronger sense of ownership. Those are the qualities that are hard to get from prompting alone.

### The accuracy flag

On prompt 2, the fine-tuned model invented a warranty term that was never in the training data (a specific replacement window) and used a grass-type word that does not match the client's actual products. With only 15 training examples, the model filled gaps by guessing in order to sound on-brand. For a customer-facing assistant that can make commitments to paying customers, a confidently invented warranty is a liability, not a feature. This finding is a large part of why the recommendation came out the way it did.

## Cost analysis (Azure AI Foundry, real billing)

The word "expensive" is doing real work in the decision, so here are the actual numbers from this project. These come straight off the Azure bill for the fine-tuned GPT-4.1 deployment in US East 2, billed in euros. They are real, not illustrative. Rates vary by model, region, and date, so treat the exact figures as a snapshot rather than a fixed price list.

![Cost breakdown showing that nearly 99% of one day of spend on a fine-tuned GPT-4.1 deployment was hosting](assets/cost-breakdown.svg)

One day of this fine-tuned model on Azure:

| Item | Meter | One day |
|---|---|---|
| Hosting | gpt-4.1-ft hosting | €54.47 |
| Training (one-time) | gpt-4.1 FT training tokens | €0.58 |
| Inference, input | gpt-4.1 input tokens | €0.02 |
| Inference, output | gpt-4.1 output tokens | under €0.01 |
| Inference, cached input | gpt-4.1 cached input | under €0.01 |
| **Total** | | **€55.07** |

Read that table again, because it is the whole argument. The training was a one-time 58 cents. Running the actual evaluation against the model cost a few cents. Almost the entire bill, €54.47 out of €55.07, was hosting: the fee to keep the deployment alive and reachable, whether or not a single customer sends a message.

Extrapolated from that one real day:

- Hosting per hour: about €2.27.
- Hosting per month: about €1,630 (€54.47 times 30).
- Hosting per year: close to €19,900.

So a single fine-tuned model sits at roughly €1,600 a month before it does any meaningful work, and that figure is driven almost entirely by availability, not usage. A base GPT-4.1 deployment with RAG carries no such standing charge. You pay per token for what you actually use, and the per-token usage in this test was a rounding error. (Azure does offer a lower-tier developer deployment that drops the hourly hosting fee in exchange for no SLA and the risk of deprovisioning, which is fine for experiments but not for a production assistant.)

The trade tilts on volume. At Easy Gardens' small-business WhatsApp volume, that standing hosting charge dominates and is very hard to justify. At high volume, fine-tuning can let you remove a long system prompt and the few-shot examples from every single call, and those token savings can eventually offset the hosting fee. This client is nowhere near that point, so the baseline won clearly.

## Decision, and when fine-tuning would win

For this client, at this volume, with this dataset size: RAG plus a few in-prompt examples gives most of the voice at a fraction of the running cost, and keeps changeable facts (prices, warranty terms, product specs) in a place that can be updated without retraining.

Fine-tuning becomes the right call when:

- Message volume is high enough that removing a long system prompt and few-shot examples from every call saves more in tokens than the hosting fee costs.
- There is a large, curated, fact-checked dataset, so the model is not guessing policy to sound right.
- Brand voice is a measured business advantage and prompt engineering has stopped improving.

## What I would do next at scale

- Grow the dataset to hundreds or thousands of cleaned, verified examples, with a held-out test set rather than a handful of eyeball checks.
- Keep all factual claims in RAG, never in the weights.
- Add an automated brand-voice scorer so regressions show up before customers see them.

## Limitations

- 15 training examples is small. The tonal gains are real but the dataset is not large enough to trust the model with unsupervised factual claims, as the accuracy flag showed.
- The evaluation is five prompts scored by hand, not a statistical benchmark. It is enough to make a cost-aware decision, not enough to make a universal claim about fine-tuning.
- Conclusions are scoped to this client, this volume, and this base model. They are not a verdict on fine-tuning in general.

## Repository structure

```
README.md                      This case study
linkedin-post.md               Short write-up for sharing
assets/cost-breakdown.svg      Cost infographic from the real Azure bill
dataset/sample-redacted.jsonl  Redacted sample of the JSONL training format
prompts/system-prompt.md       The brand-voice system prompt
prompts/evaluation-prompts.md  The five evaluation prompts and scoring traits
results/pre-vs-post.md         Before and after model outputs, side by side
```

## Acknowledgments

Thanks to Easy Gardens Landscape Works for permission to document this work using their real (anonymized) customer conversations.
