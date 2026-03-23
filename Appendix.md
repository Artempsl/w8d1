Appendix: Retrofit Audit Working Notes (Path B)

---

**Artifact:**
LangGraph-based storytelling pipeline — `github.com/Artempsl/generate_script`
FastAPI server (port 8001) + LangGraph agent + OpenAI APIs + Pinecone + Cohere + TTS-1

**Primary user journey:**
User sends `{topic, genre, duration}` via n8n webhook → system generates segmented script → synthesises MP3 audio per segment → extracts entity metadata → returns complete storytelling package (~66–127s per R)

**Hotspots (compute / data movement):**
- 🔥🔥 TTS fan-out — 1 API call per segment; scales with story duration and model choice
- 🔥 Segmentation model — direct multiplier on all downstream TTS calls
- ⚠️ Sequential TTS execution — Cloud Run idles between calls; vCPU-seconds wasted
- ⚠️ Script gen retry loop — up to 3× full LLM calls (≤35K tokens each) on validation failure
- ⚠️ Entity extraction — separate GPT-4o-mini call on already-processed text; no batching

**Green opportunities (prioritised):**
1. ✅ **[Done]** Replace gpt-4o with gpt-5.4 for segmentation → 62% fewer TTS calls/R
2. 🔧 **[Quick win]** Parallel TTS via `asyncio.gather()` → ~70% reduction in elapsed/R
3. 🔧 **[Quick win]** Migrate to GCP `europe-north1` → 84% lower orchestration carbon intensity
4. 📐 **[Strategic]** Semantic cache on script gen using existing Pinecone + Cohere → potential ~0 tokens/R on cache hits

**What I would measure to prove improvement:**
TTS calls/R · total tokens/R · elapsed time/R · retry rate · cost/R · GCP vCPU-seconds/R · semantic cache hit rate

**Risks / tradeoffs:**
- Parallel TTS may hit OpenAI rate limits → mitigate with `asyncio.Semaphore(5)`
- Semantic cache threshold tuning required — too low returns wrong stories
- Region migration adds ~15–20ms latency (negligible vs 60–90s total)
- OpenAI inference (~90% of compute) remains a carbon black box regardless of all improvements

