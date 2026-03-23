Speaker Notes

**Title Slide — Green Tech Retrofit Audit: AI Storytelling Pipeline**
> Path B retrofit audit of a production-ready LangGraph pipeline that generates storytelling scripts with audio. Built during AI bootcamp. Primary audience: lab reviewer familiar with GSF framework.

---

**Slide 1 — Hook: Why Green Matters in This Pipeline**
> The hook is the TTS fan-out problem: our LangSmith evaluation showed that gpt-4o produces 26 segments per story vs gpt-5.4's ~10 on 1-minute scripts. For longer stories the gap grows further. Since TTS makes one API call per segment, model choice directly multiplies downstream compute. This is measurable, traceable, and fixable — making it an ideal green audit target.

---

**Slide 2 — One Unit of Value (R)**
> R is defined at the package level, not per-segment or per-API-call, because that's the unit a user pays for and waits for. This lets us express cost, energy, and latency all "per storytelling package" — which is also what we measured in LangSmith experiments. SCI boundary starts at the FastAPI endpoint and ends when all output files are persisted to disk.

---

**Slide 3 — Assessment Defense: Compute Hotspots**
> The pipeline is sequential with no parallelism between stages. The biggest single lever is segmentation model choice — it's a force multiplier on TTS. Entity extraction is a secondary hotspot: it's a full LLM call on text we already processed, with no batching opportunity today. The retry loop is a worst-case risk rather than a guaranteed cost, but it's worth naming for the audit.

---

**Slide 4 — Assessment Defense: Honest Assumptions**
> The two-layer split is the most important honesty move on this slide. GCP orchestration is measurable and improvable via region choice. OpenAI inference is where the real energy goes — and it's opaque. Our green levers are therefore: (1) reduce call count, (2) choose greener GCP region, (3) advocate for OpenAI transparency. This framing avoids greenwashing.

---

**Slide 5 — Hotspots × GSF Pillars**
> Hardware pillar now maps to a concrete and honest observation: sequential TTS execution means the Cloud Run instance sits mostly idle waiting for API responses. With asyncio.gather() parallelisation, vCPU-seconds per R drop proportionally to segment count. No owned GPU/CPU hardware in this pipeline — Hardware pillar applies only at the orchestration layer.

---

**Slide 6 — Solution 1: Choose the Right Segmentation Model**
> This is the single highest-leverage change in the audit — and it's already done. The LangSmith evaluation ran 3 models × 10 examples each, measuring 13 metrics including boundary similarity against a 10-segment ground truth. gpt-5.4 matches the ground truth almost perfectly (0.989) while gpt-4o over-segments 2.6×. The green benefit is automatic: fewer segments = fewer TTS calls = less compute per R, with better output quality.

---

**Slide 7 — Solution 2: Parallelize TTS — Stop Waiting in Line**
> This is a quick-win code change — likely 10-15 lines. The current implementation uses a synchronous loop over segments. asyncio.gather() is already available since the server uses FastAPI (which is async-native). The semaphore is an important caveat — we should mention it to avoid looking naive about rate limits. Hardware pillar applies because GCP Cloud Run bills per vCPU-second; less wall-clock time per request = fewer billable seconds.

---

**Slide 8 — Solution 3: Semantic Prompt Caching — Don't Recompute What You Already Know**
> This is the most architecturally interesting change. The key insight is that Pinecone is already there — we're not proposing new infrastructure, just a new use of existing infrastructure. The threshold (0.92) is a tuning parameter: too low → wrong stories returned; too high → cache never hits. A TTL of 24–48h balances freshness vs. efficiency. The retry loop disappears for cache hits — that's a free bonus since validation failures on cached content are impossible.

---

**Slide 9 — Solution 4: Move Orchestration to a Greener Grid**
> This is the cheapest green win on the list — one deployment flag, no engineering effort. The CFE data is from Google's public sustainability reports (2024). The honest framing is key: we can make our orchestration 6× greener, but OpenAI's inference layer is still a black box. This slide pairs with the honesty caveat on slide 11 — we should not claim "carbon neutral" based on region choice alone.

---

**Slide 10 — What We Would Track — 1–2 Weeks**
> Most of these metrics are partially available today — execution_report.txt already logs tokens and elapsed time. The gaps are: no per-request TTS call count, no retry rate counter, no GCP Carbon Footprint (needs cloud deployment). Week 1 is purely instrumentation — add counters, deploy to GCP. Week 2 is the first measurable green improvement.

---

**Slide 11 — What This Audit Does Not Claim**
> The caveats slide is where the audit earns credibility. The key distinction from the lesson: SCI is not "carbon neutral" — it's a rate (gCO₂eq per R) that we want to minimise over time. We can't compute it fully today, but we know exactly what's missing and how to get it. That's an honest and defensible position.

---

**Slide 12 — Before/After: What We Expect to See**
> Both hypotheses are deliberately narrow: they only claim what we can measure. Hypothesis A is about wall-clock time, not energy directly — but vCPU-seconds is a reliable energy proxy for Cloud Run. Hypothesis B is about the GCP layer only — we explicitly do not claim that OpenAI inference carbon changes. This keeps us honest and avoids the greenwashing trap.