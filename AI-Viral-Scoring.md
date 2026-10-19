# AI Viral Scoring System

Auto-Clips uses multimodal AI (powered by Google Gemini) to identify, rank, and extract the most engaging moments from raw video dialogues.

---

## 🧠 How the AI Analyzes Videos

Rather than cutting video blindly at fixed time intervals, the AI analyzes the spoken transcript, dialogue sentiment, and conversational pacing across four core dimensions:

### 1. Hook Strength (Weight: High)
- **First 3 to 5 Seconds**: Does the speaker immediately introduce an intriguing premise, counterintuitive statement, or high-stakes question?
- Content with weak openings is penalized, while segments that immediately grab attention receive high priority.

### 2. Standalone Narrative Arc (Weight: High)
- **Context Independence**: Can a viewer scrolling through their feed understand the clip without having seen the rest of the full video?
- The clip must have a distinct beginning, middle explanation, and conclusion or punchline.

### 3. Emotional Resonance & Virality Potential (Weight: Medium-High)
- Evaluates surprise, humor, actionable advice, inspiration, or strong opinion.
- Moments that evoke curiosity, debate, or sharing are scored highest.

### 4. Pacing & Delivery (Weight: Medium)
- Evaluates speech cadence, minimizing long awkward silences while preserving natural comedic or dramatic pauses.

---

## 📊 Virality Score Scale

| Score Range | Classification | Recommendation |
|---|---|---|
| **0.90 – 1.00** | Exceptional Viral Potential | Top candidate for YouTube Shorts and TikTok |
| **0.80 – 0.89** | High Engagement | Excellent secondary clip or LinkedIn/Instagram reel |
| **0.70 – 0.79** | Good Discussion | Suitable for informative carousels or community clips |
| **Below 0.70** | Excluded | Filtered out by the engine to ensure only quality clips are rendered |

---

## 💡 Tips to Maximize Viral Scores

1. **Category Alignment**: Set the appropriate Content Category in the studio (e.g. *Interview* vs. *Gaming*) so the AI looks for genre-specific cues.
2. **Clear Dialogue**: Videos with crisp audio and clear speaker dialogue yield significantly more accurate transcriptions and better viral cuts.
