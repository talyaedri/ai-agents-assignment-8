# Codex prompt

Original request: “בוא נבצע את מטלה 8 שנמצאת בתיקייה”

## Implementation brief derived by Codex from the assignment

Use memory-design.md as the specification. Build a self-contained Colab notebook from starter.py and recipes.json. Use a low-cost chat model to interpret messages, LangGraph tools for writes and reads, and Python to enforce recipe eligibility. Preserve the supplied Supabase schema and Colab Secrets integration. Include the graph, ordered T1–T8 checks with Store inspection, the restart boundary, and review and deletion. Distinguish local checks from actual Colab runs and never invent outputs.

## Follow-up debugging brief

Check the live Store and checkpoint before changing the code. Prevent temporary guest rules from persisting, separate people from ingredient tags, and make questions about existing memory read-only. Repeat the full sequence with new thread IDs after the fixes.
