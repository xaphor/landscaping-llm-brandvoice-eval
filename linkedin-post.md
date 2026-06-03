A client asked me to fine-tune an AI model for them. I built it, ran an A/B evaluation, and then recommended they not deploy it.

Here is what happened.

Easy Gardens Landscape Works, a UAE landscaping company, wanted a WhatsApp assistant that actually sounded like them. Warm, honest, never over-promising, always "we" and never "they". They had years of real customer chats, so I ran supervised fine-tuning (SFT) on GPT-4.1 in Azure AI Foundry, using that history as training data with all PII stripped out first.

Then I set up an A/B evaluation. Same five customer questions, same system prompt, same retrieval-augmented generation (RAG) layer in both arms. The only variable was the fine-tune. Arm A was the base model. Arm B was the fine-tuned model.

Arm B was genuinely better. Warmer, shorter, quicker to take ownership of a complaint, more willing to give an honest "no". But two findings settled it.

One. On a lawn-care question, the fine-tuned model hallucinated a warranty it was never trained on. With a small dataset, it filled the gap to sound right. For a customer-facing assistant, a confident hallucination about warranty terms is a liability, not a feature.

Two. The cost. Here is one real day of the fine-tuned deployment from my Azure bill:

Hosting: €54.47
Training, one-time: €0.58
Inference across the whole test: a few cents

Almost the entire bill was hosting. That is the standing fee to keep a dedicated fine-tuned deployment alive, before it answers a single message. It works out to roughly €1,630 a month, close to €19,900 a year, for one idle model.

My recommendation: keep the base model, hold the facts in RAG so they stay updatable, and carry the brand voice with few-shot prompting, meaning a handful of example exchanges placed inside the system prompt. That reproduced most of the voice for the price of a few extra tokens per call, with no hosting fee.

Fine-tuning earns its place at high request volume, or with a large, verified dataset and a proper held-out eval. This client was nowhere near that line.

The most useful thing I delivered on this project was a "no".

Full write-up, the real cost breakdown, and the before and after results are in the repo. Link in the comments.

#AIEngineering #LLMOps #Azure #RAG
