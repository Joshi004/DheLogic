# TechSergy — Pitch Speeches

---

## Part 1 — Networking Intro (30 to 90 seconds)

*Use this when someone at a networking event asks "so what do you do?" Pick the version that fits how much time you have.*

---

### The 30-Second Version

*When you're being introduced or have very little time.*

> I'm an engineer, and I run a company called TechSergy. We help companies cut their AI bills — usually by 80 to 90 percent — without touching quality.
>
> The short version: most companies are using the AI equivalent of a bazooka to kill a mosquito. We figure out what the right tool actually is, build it for them, and only charge a share of the savings. So if it doesn't work, we don't get paid.

---

### The 90-Second Version

*When someone asks a follow-up or you have a real conversation window.*

> I run TechSergy. We're an AI engineering company, but the thing we specifically do is fix AI inference costs for businesses that are overpaying.
>
> Here's the problem we keep seeing: most companies built their AI features fast — which was the right call at the time. They grabbed the best available model, GPT-4 or Claude, and plugged it in. It worked, so they shipped it. But now that thing is running millions of times a month, and it's one of the biggest line items in their tech budget.
>
> The issue is those frontier models are overkill for most of what they're being used for. It's like using a bazooka to kill a mosquito — it works, but it's not the right tool. We come in, look at what they're actually doing with AI, and replace the expensive general model with a small, specialized one built exactly for that task. Same quality, proven by benchmarks, but 80 to 90 percent cheaper to run.
>
> The business model is straightforward: we don't charge upfront. We take a cut of the savings we generate. If we can't save you money, we don't make money.
>
> What kind of company are you at?

---

### Tips for Networking Delivery

- **Lead with the problem, not the company name.** Most people remember "they fix AI overspending" before they remember "TechSergy."
- **The bazooka line is your hook.** If someone smiles or nods at that, they've felt the pain — go deeper.
- **End with a question.** It turns a pitch into a conversation and tells you instantly whether there's a fit.
- **Don't mention fine-tuning, distillation, or quantization** unless they ask how it works. Jargon stops the conversation.
- **The no-upfront-cost model is your closer.** Save it for when they ask "so how do you charge?" — it lands better as an answer than as a feature.

---

---

## Part 2 — Full Stage Presentation (10–12 minutes)

*For panels, demo days, or speaking slots.*

---

## Speaker Notes

- Sections marked **[PAUSE — audience]** are genuine two-way moments. Take 3–5 real answers each time. Their words will do half the work for you.
- Numbers in **[brackets]** are cited in the Sources section at the end. Never read the citation aloud — just state the fact.
- Speak slowly through the "ticking clock" section. That's where the urgency lands.
- The close should be calm and direct. You're an engineer making a case, not a salesperson closing a deal.

---

## Opening — Audience Engagement

Good [morning / evening], everyone.

I want to start with two questions. And I genuinely mean this — I'd like to hear real answers from the room.

**First question: what's the most impressive progress you've seen in AI over the last two or three years?**

*[PAUSE — audience. Take 3–5 answers.]*

Good. Now the harder one.

**Second question: what are the biggest problems with AI that companies are actually dealing with today?**

*[PAUSE — audience. Take 3–5 answers.]*

I'll bet you heard some version of the same five things. Let me put them up:

- Speed of inference
- Reliability and consistency of responses
- Cost of execution
- Unpredictability of that cost
- Data privacy and control

Every company building on AI is wrestling with at least three of those right now. These aren't theoretical concerns. They're showing up in engineering post-mortems and CFO spreadsheets every quarter.

So before we talk about solutions — let me ask you one more question. What does a *good* engineering solution actually look like?

I'd say it has to be cost-effective. It has to be right-sized for the problem. It has to be sustainable over time. And it has to be fast enough to matter.

Keep those four criteria in mind. We'll come back to them.

---

## Section 1 — The Scale of the Problem Nobody Talks About

Here's the thing about AI that most conversations miss.

People talk about AI like it's all one thing — a powerful general model answering big, open-ended questions. Frontier AI. The impressive stuff.

But that's not how AI is actually *used* at scale in production.

By 2026, inference — running AI models in production — hit **$20.6 billion in annual spend**. That's more than training for the first time ever. And it accounts for **60 to 80 percent of enterprise AI compute spending** today. Some analysts put the lifetime inference share even higher: **80 to 90 percent of the total cost of a production AI system is inference**, not building it. [1, 2]

Think about what that work actually looks like at the task level.

A legal tech company extracting a specific clause from a contract. A fintech platform classifying a transaction. A healthcare system tagging a patient record. An e-commerce company routing a support ticket into one of twelve categories.

These are not creative, open-ended tasks. They are the same prompt, applied to thousands of slightly different inputs, millions of times a month. Structured. Repetitive. High-volume.

And here is what almost every company is doing with them right now:

They're routing them through GPT-4 and Claude.

---

## Section 2 — The Bazooka and the Mosquito

I want to tell you a story about a specific engineering team

They built a feature early in the AI boom. A small model call that read an incoming support ticket and tagged it with one of twelve categories. A few words in, one label out. It worked on day one, so they moved on — exactly what they'd been asked to do.

Eighteen months later, that quiet little step was running millions of times a month. Every ticket. Frontier model. Frontier prices. When someone finally pulled the numbers, picking one label from a list of twelve was costing more than two engineers' annual salaries — every single year. For a classification task. [Story sourced from our own client work — the pattern is confirmed by published data showing document processing through GPT-4 costs $50,000 per year for a volume where a fine-tuned model costs $5,000.] [3]

The engineer wasn't careless. He was *fast* — which was the whole job at the time. The model was capable, so it got deployed. Nobody went back.

This is what I call the bazooka problem.

You don't use a bazooka to kill a mosquito in your living room. The bazooka *works*. It will absolutely deal with the mosquito. But it is not the right tool. And using it anyway has a cost — financially, practically, and compoundingly.

Reaching for a massive frontier model to solve a small, well-defined, repetitive problem is the same mistake. And the cost data confirms exactly this: **organizations that route every workload through frontier models pay $18.40 per million tokens on average. Organizations using a tiered approach — right-sized models for right-sized tasks — pay $2.31 per million tokens.** That's an 8x difference. Not a rounding error. [4]

The research is just as clear on what a properly sized alternative looks like. A fine-tuned small model built for a specific task:

- Costs **29 to 130 times less** per token than a frontier API [3, 5]
- Achieves **90 to 95 percent of the performance** of a large model on that specific task [5]
- Runs faster — often in milliseconds rather than seconds

One company replaced their GPT-4 document processing pipeline with a fine-tuned small model. **95% cost reduction. Four times faster.** Same accuracy. [6]

That is the "right tool for the problem" — applied to AI.

---

## Section 3 — The Ticking Clock

"Okay," you might say, "but the current pricing is manageable. Tokens are actually getting cheaper."

That part is true. Token prices have fallen dramatically. But here's what you're not accounting for.

**73 percent of enterprises say their AI costs exceeded original projections** — even as per-token prices were falling. Why? Because consumption grew faster than prices fell. The median developer now burns 51 million tokens per month. Agentic AI sessions consume one to three and a half million tokens per task. The meter runs faster as you build more. [4]

But the deeper issue isn't the volume. It's the floor.

Every token you buy today is being partially subsidized. The companies charging you for frontier AI inference are not yet profitable at current prices. OpenAI reported **$5 billion in losses in 2024 on $3.7 billion in revenue**. That's roughly $1.35 in costs for every dollar of revenue. [7] The difference between what you pay and what it actually costs to run these models is being covered by venture capital — by investors who are betting on future returns.

Several of these companies are heading toward public markets. When they get there, the pressure to price toward profitability will be real and sustained. The token prices you're planning your AI budget around today are not the prices you will be paying in three years.

Now think about that sequence. Your customers will have adopted AI-powered features. They'll depend on them. You'll be locked into the pipeline. And you won't have the pricing power to absorb rising costs — because your customers won't pay more just because your vendor's IPO happened.

The companies that don't right-size their AI now will be the ones who can't afford the second wave.

---

## Section 4 — Why Companies Haven't Fixed This

So why isn't every company already doing something about it?

We've had this conversation with dozens of CTOs and engineering leaders. The answers are always some version of the same three things.

**"This isn't our core business."** Building and fine-tuning specialized models takes real ML research expertise. Most engineering teams don't have it in-house, and they shouldn't have to.

**"It takes too long."** Building an internal AI research team to deliver something meaningful takes 12 to 18 months before you see the first real output. Meanwhile the business needs results this quarter.

**"What if we invest all that and the model still isn't good enough?"** This is the most reasonable fear of the three. A cheaper model that's also *worse* is not a saving. It's a liability with a discount attached to it.

These are legitimate blockers. They explain precisely why the problem persists. They are not reasons the problem can't be solved.

---

## Section 5 — What TechSergy Does

This is exactly what we built TechSergy to solve.

We come in, audit your current AI pipeline, and tell you honestly — *honestly* — whether there is a case for optimization. If there isn't, we say so. We don't sell projects that don't make sense.

If there is a case, here's what the work looks like:

**We question the spend first.** We map every inference call in your production system against the actual complexity of the task. Most teams are surprised by what they find — significant portions of their AI bill are going to tasks that a specialized model handles just as well for a fraction of the cost.

**We estimate the savings before you commit to anything.** We put a real number on the table. Not a range. Not a guess. A number we can defend with benchmarks run on your actual data.

**We build the right tool for your specific problem.** Fine-tuning, distillation, quantization, self-hosted inference — whatever the combination your task requires. Not a generic solution off the shelf. A system sized to the problem actually in front of you.

**We prove quality before anything goes live.** The optimized system does not touch production until it has been benchmarked against your current pipeline and meets the quality bar you've agreed to. Evidence first, claims second. If we cannot prove quality holds, it does not ship.

The published results for this kind of work are consistent: **90% cost reduction is achievable for high-volume, repetitive inference tasks when moved to purpose-built models.** Some teams see 95 to 97 percent. [3, 6, 8]

---

## Section 6 — The Business Model

Here's the part that surprises most people.

We don't charge you upfront.

The audit, the research, the model development, the benchmarking, the transition — we carry that. We take a share of the savings we generate for you. If we save you a hundred dollars a month, we keep forty and you keep sixty. If we don't save you money, we don't get paid.

That's how confident we are in the work. And it's the only model that puts our incentives exactly where yours are.

You take on no capital risk. You get a clear, measurable outcome. And you retain 60 percent of savings that your business would otherwise be leaving on the table every single month.

---

## Section 7 — What You Get Back Beyond the Savings

The cost reduction is the headline. It's not the whole story.

When you replace a rented frontier model with a system built for your task, you get back things you had quietly given away.

**You own the intelligence.** The model, the configuration, the artifacts — they're yours to run, maintain, and improve. You are no longer renting your core capability from a third party on their terms and at their price.

**Your cost becomes predictable.** A projectable number instead of a meter that runs faster every time your product grows. The average enterprise AI budget grew from $1.2 million a year in 2024 to $7 million in 2026 — nearly a six-fold increase in two years. [9] That trajectory needs a structural answer, not quarterly optimism.

**Your data stays inside your walls.** When your work requires it — and in regulated industries like healthcare, finance, and legal, it often does — inference runs in your own environment. Sensitive data does not travel to a third party's servers.

**You hold the steering wheel.** Full control and full predictability over the system your business actually runs on.

And one more thing — because this matters, and because no one is accounting for it.

**The environmental cost of AI inference is not small.** The AI industry currently processes approximately **2.5 billion queries per day**, consuming roughly **750 megawatt-hours of electricity every single day.** Ten days of inference consumes more energy than training GPT-4 from scratch. [10] Every over-sized model call that gets replaced with a right-sized one removes real energy from that number — permanently. Every dollar we save a client is a structural reduction in waste that compounds as long as that system runs.

Saving money and reducing environmental footprint are the same action. That matters.

---

## Close — The Call to Action

We are engineers trying to solve a real problem the right way.

Not the fastest way. Not the most impressive-sounding way. The *right* way: cost-effective, right-sized, sustainable, and proven.

The first wave of AI was about making things possible. The wave we're in now is about making them sustainable — cheaper to run, owned instead of rented, and under your control.

We're a small, senior team. We do one thing. We take the bazooka and replace it with the right tool — precisely, measurably, with the quality proven before anything ships.

Come talk to us. Let's look at your pipeline together. If there are savings there, we'll find them. And we'll share them with you.

Thank you.

---

## Research Sources

*All statistics cited in this speech. Numbers should be verified before each presentation as AI cost data moves quickly.*

1. **Gartner / Oplexa (2026):** Inference accounts for 55–80% of enterprise AI GPU spend; reaching 65%+ of AI-optimized IaaS by 2029. — [AI Inference Cost Crisis 2026](https://oplexa.com/ai-inference-cost-crisis-2026/) | [Introl Blog](https://introl.com/blog/ai-inference-vs-training-infrastructure-economics-diverging)

2. **Finout / IO.net (2026):** Inference spending reached $20.6B in 2026, surpassing training spend for the first time. Inference = 80–90% of a production AI system's lifetime cost. — [The New Economics of AI](https://www.finout.io/blog/the-new-economics-of-ai-balancing-training-costs-and-inference-spend) | [AI Training vs Inference](https://io.net/blog/ai-training-vs-inference)

3. **Nanonets / Ertas AI (2025):** Processing 10,000 documents/day via GPT costs ~$50K/year; fine-tuned equivalent costs ~$5K/year (90% reduction). Fine-tuned models reach 90–95% of large-model performance. — [Fine-Tuned Models vs GPT-4](https://nanonets.com/blog/fine-tuned-models-vs-frontier-cost/) | [Ertas AI Comparison](https://www.ertas.ai/blog/fine-tuned-slm-vs-gpt4-enterprise)

4. **Optimum Partners / Deloitte (2026):** Frontier-only routing = $18.40/million tokens; tiered architecture = $2.31/million tokens. 73% of enterprises report AI costs exceeded projections. — [AI Token Costs](https://optimumpartners.com/insight/ai-token-costs-and-how-they-might-wreck-your-budget/) | [Deloitte: AI Tokens](https://www.deloitte.com/us/en/insights/topics/emerging-technologies/ai-tokens-how-to-navigate-spend-dynamics.html)

5. **Premai Blog (2025):** Phi-3 fine-tuned = $0.13/million tokens vs GPT-4o ~$3.75/million tokens (29x cheaper). Local inference 50–130x cheaper than frontier API at scale. — [Fine-Tuning Phi-3 & Gemma 2](https://blog.premai.io/fine-tuning-phi-3-gemma-2-the-budget-path-to-gpt-4-performance-at-a-fraction-of-the-cost/)

6. **Recruitly.io / AlterSquare (2025–2026):** 95% cost reduction + 4x speed improvement by switching to smaller model for structured data extraction. Hybrid routing achieved 97% cost reduction. — [GPT-4 to SLM Migration](https://altersquare.io/gpt-4-to-slm-migration-decision-when-smaller-models-good-enough-or-costly/)

7. **Investing.com / MindStudio (2025):** OpenAI reported ~$5B in losses on ~$3.7B revenue in 2024, confirming current pricing is investor-subsidized. — [AI Token Pricing Crisis](https://www.investing.com/analysis/the-ai-token-pricing-crisis-behind-openai-and-anthropics-revenue-race-200680777) | [AI Pricing Shock](https://www.mindstudio.ai/blog/ai-pricing-shock-end-of-cheap-subscriptions)

8. **LockLLM / Mirantis (2026):** Inference optimization combining quantization + batching + routing achieves 50–90% cost reduction in production environments. — [How to Cut AI Inference Costs](https://www.lockllm.com/blog/reduce-ai-costs) | [Inference Costs Guide](https://www.mirantis.com/blog/inference-costs/)

9. **Menlo Ventures / Oxford Economics (2026):** Average enterprise AI budget grew from $1.2M (2024) to $7M (2026). AI is now the fastest-growing category in enterprise IT spend. — [State of GenAI in the Enterprise](https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/) | [AI Share of Enterprise Budgets](https://www.oxfordeconomics.com/resource/the-ai-share-of-enterprise-tech-budgets-is-set-to-rise-sharply-worldwide/)

10. **Antarctica.io / CNaught / Google (2025):** 2.5 billion AI queries/day = ~750 MWh of electricity per day. 10 days of inference > energy to train GPT-4. Google discloses 0.03g CO2 per Gemini text prompt. — [One-Token Model](https://antarctica.io/research/one-token-model) | [How Much Carbon Does AI Use](https://www.cnaught.com/blog/how-much-carbon-does-ai-actually-use-and-why-its-so-hard-to-find-out/) | [Devera: Environmental Impact](https://devera.ai/resources/environmental-impact-ai-energy-carbon/)

---

*Last updated: June 2026. Verify cost figures before each presentation — AI pricing data changes quarterly.*
