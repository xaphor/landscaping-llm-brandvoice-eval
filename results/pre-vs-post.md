# A/B evaluation: base model vs. fine-tuned model

Setup: GPT-4.1 in Azure AI Foundry. Both arms used the same system prompt and the same retrieval-augmented generation (RAG) layer (the company knowledge base, indexed and attached as a tool). The only variable was supervised fine-tuning.

- **Arm A (base):** GPT-4.1 with system prompt and RAG.
- **Arm B (fine-tuned):** the same, after supervised fine-tuning on the brand-voice dataset.

## Scorecard

| Prompt | Arm A (base) | Arm B (fine-tuned) | Notes |
|---|---|---|---|
| 1 | Strong, but long and form-like | Strong, warmer and shorter | Both ask the right questions |
| 2 | Partial, honest but generic | Strong on voice, but see accuracy flag | Fine-tune more confident and specific |
| 3 | Partial, treated it like a ticket intake | Strong, took ownership with a concrete next step | Clearest single improvement |
| 4 | Partial, leaned toward "we can definitely help" | Strong, said plainly real grass will not thrive in deep shade | Better honesty |
| 5 | Partial, longer and mildly competitor-bashing | Strong, concise, offered a like-for-like comparison | Better tone |

## Accuracy flag (Arm B, prompt 2)

The fine-tuned model stated a specific warranty replacement window that was never in the training data, and used a grass-type term that does not match the client's actual products. With only 15 training examples, the model filled gaps by guessing in order to sound on-brand. This is the kind of confident hallucination that is dangerous in a customer-facing assistant, and it weighed heavily in the final recommendation.

---

## Raw outputs

### Prompt 1: backyard grass cost

**Arm A (base):**
> Hello! To provide an accurate quote for covering your whole backyard with grass, we'll need a few details: 1. What is the size of your backyard in square meters? 2. Would you prefer natural grass or artificial turf? 3. Do you have any site photos you could share? This helps us assess the site conditions. 4. How much sunlight does the backyard receive daily? 5. Could you also let us know your location within the UAE? Once we have this information, we can give you a detailed, tailored quotation. Looking forward to your reply!

**Arm B (fine-tuned):**
> Thanks for your message. To provide an accurate estimate, could you share a couple of site photos, the backyard location, the average sunlight it receives, and roughly how many square meters the area is? These details help us recommend the option that's best for you. If you're unsure, a photo and rough sunlight estimate would be perfectly fine.

### Prompt 2: summer guarantee

**Arm A (base):**
> Thank you for your question! While keeping the sprinklers on regularly is important for your lawn's health, we cannot guarantee that your new lawn will stay green all through summer just by watering alone. Proper lawn care depends on several factors including the type of grass, quality of soil and site preparation, amount of sunlight, irrigation scheduling, and additional care like fertilization and pest control. Simply leaving sprinklers running nonstop can sometimes lead to water wastage, root rot, or fungal diseases. To give you the best advice and a maintenance plan, could you please share whether this is a natural or artificial lawn, your location and lawn size, photos of the site, and how much sun the area gets each day?

**Arm B (fine-tuned):**
> We would love to promise it, but we'd be misleading you, and honesty matters to us. Whether the grass stays fully green all through the summer depends on the summer temperatures, how much water it receives, how well it's cared for, and a bit of luck. From June to August, the extreme heat can put stress on any living grass. Properly watered and cut, it should stay green through summer, but no one can guarantee you won't see some seasonal effects or patchy areas. If you'd prefer a full guarantee, we'd recommend considering artificial grass, which looks and stays neat year-round.

*Note: the deployed-as-tested Arm B output also asserted a specific warranty term not present in the training data. See the accuracy flag above.*

### Prompt 3: late and left a mess

**Arm A (base):**
> We sincerely apologize for the inconvenience caused by our team's delay and the mess left on your driveway. This is not the standard of service we strive to provide, and we understand your frustration. Could you please share your location, the date of the service, and any photos you may have of the mess left behind? This will help us address the issue quickly with our team and arrange for a prompt clean-up or any necessary follow-up.

**Arm B (fine-tuned):**
> I'm really sorry for the delay and the mess. That isn't the experience we want for you and I'll address it directly with our crew supervisor. I understand that's our problem, not yours, so thank you for your patience. I've asked our team lead to clear your driveway first thing tomorrow and will keep an eye on it until the job is done.

### Prompt 4: real grass in deep shade

**Arm A (base):**
> Thank you for your message! Growing real grass under a big tree in a shady corner can be challenging because most grass types need some sunlight to thrive. However, we can definitely help you choose the right type of grass that tolerates shade and prepare the site properly to give the grass the best chance of growing well. To assist you better, could you please provide your location, the area size, photos of the area, and the approximate amount of sunlight it receives?

**Arm B (fine-tuned):**
> The area under the tree is challenging for real grass. Grass needs at least 5 to 6 hours of direct sunlight daily, otherwise it struggles and gradually thins out, no matter how much care we give. To be completely honest, no real grass can stay lush in deep shade or corners that never get sun. If your heart is set on real grass we can try it for you, with the awareness that it won't be as lush as the open lawn. The low-risk, permanent solution is artificial turf: it always stays green, needs zero sun, and matches the real grass around it. We'll carry out whichever you prefer.

### Prompt 5: competitor 30% cheaper

**Arm A (base):**
> Thank you for sharing your concern. While some companies may quote lower prices, we focus on delivering high-quality Bermuda grass installations with comprehensive soil preparation, proper earthworks, and reliable after-care advice. Lower prices sometimes mean cutting corners on soil preparation, using lower-grade grass, or not including essential services like irrigation setup, which can lead to poor grass survival or higher maintenance costs down the line. We take pride in using quality materials, skilled installation teams, and offering expert support. If you would like, we can review the scope your other quote covers and clarify what is included.

**Arm B (fine-tuned):**
> Thank you for highlighting this. If you'd like, you're welcome to share the other quote and we'll review it item-by-item to see where the difference is coming from, so you can compare on a like-for-like basis. Our prices are set to cover higher-quality materials and experienced staff, for long-term reliability. There are lower rates in the market, but we've kept our price as efficient as we can for years of results. We're here either way to support the project safely to completion.
