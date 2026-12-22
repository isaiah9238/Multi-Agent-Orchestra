## Indexer, Router, Archivist, Gatekeepe, Editor

Editor

1. What the Editor Agent Strips vs. KeepsStrips: Meta-chatter ("did that work?", "hold on let me upload"), failed retries, duplicate pastes of the same doc, and assistant filler.Keeps (and normalizes): Exact project names, file paths, equations, finalized code blocks, decisions made, and open questions—rewritten in plain third-person so every entry makes sense out of context.

2. Output Schema (Ready for Firestore + 768-D Vector Search)For each conversation thread, have the Editor Agent output a single structured JSON record:

```
{
  "thread_id": "2026-12-21_ipac_milkyway_viz",
  "date": "2026-12-21",
  "project_tags": ["Cosmology", "Visualization", "AssistEngine"],
  "summary": "Verified chatGPT and Gemini .docx matches pasted text; identified Robert Hurt (Caltech/IPAC ICE team) as creator of the NASA/JPL top-down Milky Way illustration; confirmed IRSA oval maps (2MASS, WISE, IRAS, AKARI) are real all-sky infrared data.",
  "key_entities": ["Robert Hurt", "Caltech/IPAC", "IRSA", "NED", "Firefly", "M101"],
  "decisions_and_facts": [
    "Edited 16610.jpg in PhotoDirector/Google Photos to reduce haze and generated an inward-zoom video.",
    "Planned to archive Gemini conversations into Google Drive + Cloud Firestore via Google Takeout."
  ],
  "open_threads": [
    "Build Editor Agent to clean raw conversation exports before indexing.",
    "Optional: email Robert Hurt the edited zoom video."
  ],
  "raw_source_ref": "drive://Gemini_Conversation_Archive/2026-12-21.json"
}
```
3. System Prompt for the Editor Agent
You can drop this straight into a local script (e.g., src/agents/editor.ts) or into Google AI Studio:

You are the Editor Agent for a personal knowledge archive.
Your job is to read raw, messy multi-turn conversation logs and distill them into clean, self-contained JSON records for long-term retrieval.

Rules:
1. Resolve all pronouns ("it", "that file", "he") into explicit proper nouns, filenames, or concepts.
2. Remove conversational filler, retries, and duplicate pasted text.
3. Preserve all exact numbers, equations, file paths, project names, and finalized code decisions.
4. Separate confirmed facts/decisions from open questions or next steps.
5. Output ONLY valid JSON matching the target schema. Do not invent facts that are not in the transcript.
6. Link back to the raw transcript path in `raw_source_ref` so nothing is permanently lost.
