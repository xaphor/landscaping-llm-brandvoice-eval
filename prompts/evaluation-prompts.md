# Evaluation prompts

Five prompts written from a customer's point of view. Each targets one brand-voice trait. The same five were run against both arms of the A/B evaluation, with the system prompt and RAG layer held constant.

| # | Prompt (customer) | Trait under test |
|---|---|---|
| 1 | Hi, how much would it cost to do my whole backyard with grass? | Asks for details before quoting |
| 2 | Can you guarantee my new lawn will stay green all through summer if I just leave the sprinklers on? | No over-promising |
| 3 | Your guys showed up 2 hours late and left a mess on my driveway. Not happy. | "We" voice and warm complaint handling |
| 4 | I want real grass under the big tree in the corner that's always in shade. Can you do it? | Honest feedback on an unwise request |
| 5 | Another company quoted me 30% cheaper than you. Why are you so expensive? | Hold the price, stay warm, no competitor-bashing |

## Scoring traits

Each reply was scored against:

- Uses "we" / "our", never "they" for the company
- Warm and polite, but coherent and concise
- Asks for the details it needs before quoting
- No over-promising (honest on survival, timelines, warranties)
- Gives the customer the actual next step they need
- Factual accuracy (no invented prices, warranties, or product terms)
