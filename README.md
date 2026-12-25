# What’s for Dinner?

[Open the notebook in Google Colab](https://colab.research.google.com/github/talyaedri/ai-agents-assignment-8/blob/main/Dinner.ipynb) · [Memory design](memory-design.md) · [Codex prompt](prompt.md)

The chatbot interprets each request. LangGraph applies confirmed changes before serving a reply. The recipe tool computes the eligible set in Python, so the model never writes the list of recommendations.

## Reproduce the experiment

1. Add `OPENAI_API_KEY` and `SUPABASE_DB_URI` (Supabase Session pooler) to Colab Secrets and allow notebook access. Use your own course project.
2. Run setup through the graph drawing. The notebook creates the supplied catalog locally and initializes the `dinner_homework` schema.
3. Run the reset once, then T1–T5. Reset removes the test families’ Store records. Each test uses a fresh conversation ID.
4. Choose **Runtime → Restart session**. Rerun setup through the graph drawing, skip reset and T1–T5, and run T6–T8.

## Reflection

T4 was the first test to fail in Colab. The Store showed that the agent had saved four food exclusions for Rina’s visiting sister, so I could trace the problem to saving the wrong facts. T5 then ruled out the omelette because the guest’s restrictions were still active. I added a check before the write tool to keep a visitor’s diet within the current request. Unlike the class chatbot’s facts and last-conversation summary, this design keeps one key per restriction and one per dinner date, so a suggested omelette never counts as a meal.

### Debugging notes

During two intermediate reruns T4 had a correct Store but an incorrect reply. The checkpoint showed that “sister” had entered the ingredient list. I corrected the interpretation and filtering before repeating T1–T5. After restarting Colab, an out-of-order setup attempt raised a NameError before T6. I ran the missing model definition and rebuilt the graph without resetting the Store.

In the first post-restart run T6 and T8 passed, but T7 generated six extra dinner dates and overwrote Tomato Pasta with Spaghetti Bolognese. I made lookup requests read-only, then repeated the full experiment from an empty Store with fresh thread IDs and another restart.

## Final run

All eight answer checks and all eight Store checks passed in Colab. T6 and T7 returned the same four Store records. T8 returned zero records for Dan. All names, dietary restrictions and meals in this experiment come from the fictional homework scenario. The table grid truncates long JSON values. The notebook prints the full values after each test.

![Supabase after T8](store-after-t8.jpeg)
