# Build log: AI Law Explainer

A running record of how this was built, what went wrong and how it was fixed.
Started 9 Dec 2026. First Python project after DeepLearning.AI "AI Python for Beginners".

## What it does
Downloads four articles of the EU AI Act (4, 5(1)(a), 14(1), 50(1)) from the official EUR-Lex page, asks an LLM to explain each in plain English, and saves the results to plain_english.md.

## Lessons
- "Only use the text" in a prompt is a request, not a guarantee. You have to check the output.
- Fixing one problem can create another: banning outside knowledge removed the invented definition but made other definitions circular.
- The most dangerous error is the one that reads well. The Article 5 simplification sounds right and changes what the law covers.
- A checking step helps, but the checker can introduce errors too, especially when forced to be short.
- A second AI pass that only checks, never writes from scratch, caught errors the first pass made. But a human still has to read the final version.
- Accuracy and simplicity pull against each other in legal text.
- Most of the time went into setup (keys, folders, access), not the AI part.

## Decisions and problems, in order

1. No free Claude API. Claude Pro doesn't include API access, so I used the Google Gemini API free tier instead. Key created in Google AI Studio.

2. Keeping the key safe. The key lives in a .env file that Python reads. That file stays on my computer and is not part of this repo. I pasted the key in myself; Claude doesn't handle API keys.

3. Model name. The setup code used gemini-2.5-flash. I changed it to gemini-3.5-flash-lite, which worked on my free key.

4. Getting the law text. Claude couldn't pull the exact article text reliably, and the first version asked me to copy and paste four articles by hand. Too manual, so it was rebuilt: the notebook now downloads the page itself (requests + BeautifulSoup) and picks out each article by its position on the page. Claude checked the page structure in its browser first. It worked on the first run.

5. Run 1 problem: the AI broke its own rule. The prompt said "only use what the clause says", but for Article 5(1)(a) it added a definition of "AI system" that isn't in that clause, and then admitted the definition was unclear. The layout also changed from answer to answer.
   Evidence: evidence/run1_output.md and evidence/run1_prompt.txt
   Fix: stricter prompt (no outside definitions), one fixed layout (PLAIN ENGLISH / KEY TERMS / UNCLEAR), temperature set to 0.

6. Run 2 (10 Dec 2026): stricter prompt, fixed layout, temperature 0.
   Evidence: evidence/run2_output.md and evidence/run2_prompt.txt
   What the fix solved:
   - No outside definitions. Article 5's made-up definition of "AI system" is gone.
   - Same layout for all four articles.
   What it didn't solve, or made worse:
   - Article 5(1)(a): the plain English says the ban covers AI that "tricks people without them knowing" into "poor choices". The law covers hidden (subliminal) techniques OR deliberately manipulative or deceptive ones, which people may notice. It also talks about decisions people "would not have otherwise taken", not "poor" ones. So the simple version is narrower than the law. Nothing in the output flags this: it reads as correct.
   - Because definitions can only come from the clause, some key terms are now circular (e.g. "Providers: those who ensure that AI systems... are designed in a certain way").
   - Article 5's key terms are wrapped in brackets. The model copied the brackets from the placeholders in the prompt.

7. Run 3 setup (10 Dec 2026): goal is a clean final output.
   - Two steps instead of one: prompt 1 writes the plain English, prompt 2 checks it against the clause (missing "or" alternatives, missing exceptions, narrower or broader rule, changed meaning, added information, circular definitions) and fixes it.
   - Prompt 1 now has a worked example (a made-up shop-pricing clause), so the layout is copied from the example, not from bracketed placeholders.
   - Key terms may use everyday meanings, but never the term itself, and say "not defined in this clause" when there is nothing to go on.
   - Tries the stronger gemini-3.5-flash first and falls back to gemini-3.5-flash-lite.
   - The first drafts and the checker's findings are saved automatically to evidence/run3_drafts_and_checks.md.

8. Run 3 results (10 Dec 2026, gemini-3.5-flash).
   Evidence: evidence/run3_output.md and evidence/run3_drafts_and_checks.md
   - Article 5(1)(a) fixed: keeps both the hidden and the deliberately manipulative or deceptive techniques, and "a decision they would not have otherwise taken".
   - No brackets, no circular definitions, same layout everywhere.
   - The checker caught two things: a circular definition ("purposefully") and, in Article 50, "interact" changed to "communicate".
   - New problem: in fixing Article 50, the checker squeezed the answer into 3 sentences and wrote "if the interaction is obvious". The law says "if it is obvious that you are dealing with an AI". The longer first draft was more accurate than the corrected one.
   - Articles 4 and 5 are accurate but barely simpler than the law, and Article 5 lists 10 key terms.

9. Run 4 setup (10 Dec 2026): fixing Article 50 and readability.
   - Removed the 3-sentence limit from the checker. Accuracy now comes before length, and it must never shorten in a way that drops or blurs a condition.
   - New rule in both prompts: never blur a condition (say exactly what must be obvious, known or required).
   - At most 4 key terms, and everyday words wherever the meaning stays exactly the same.
   - Drafts and checks are saved to evidence/run4_drafts_and_checks.md.
   - Before running, the whole notebook was checked and tested with fake Gemini replies. That found and fixed four weak spots: "4 words" could be read as terms of up to four words (now "4 terms"); a "too many requests" error or empty reply would have crashed the run (now it retries up to 3 times); bold marks around FINAL would have been left in the output (now removed); and there was no clear message if no model worked (now there is).
   - The final output is also copied automatically to evidence/run4_output.md.

10. Run 4 results (10 Dec 2026, gemini-3.5-flash). Checked line by line against the law.
   Evidence: evidence/run4_output.md and evidence/run4_drafts_and_checks.md
   - All four articles accurate. Article 50 is fixed: it now says the rule does not apply if it is obvious that you are dealing with an AI, with every condition and both exceptions kept.
   - The checker caught three real errors in the first drafts: Article 4 "those workers" narrowed "staff and other persons"; Article 4 wrongly made "taking into account" the measure itself; Article 50 said providers must design the AI, when the law says they must ensure it is designed that way.
   - One small overstatement left: Article 5's key term "appreciably impairing" is explained as "noticeably or seriously weakening". "Seriously" is stronger than the law.
   - Trade-off: the stricter the accuracy rules, the closer the wording stays to the law, so Articles 5 and 50 are accurate but not very simple.

11. Human review correction (10 Dec 2026). After reading run 4 against the law, I removed one word by hand in plain_english.md: Article 5's key term "appreciably impairing" changed from "noticeably or seriously weakening a capability" to "noticeably weakening a capability", because "seriously" is stronger than the law. The unedited AI output is kept in evidence/run4_output.md.

12. Wrong version of the law (found 24 Dec 2026). The notebook downloads the AI Act as published in 2024. Regulation (EU) 2026/1744 amended the Act from 27 July 2026, before this project started, and replaced Article 4. All four runs checked the explanation against the downloaded text, so none of them could notice that the text itself was out of date. Articles 5(1)(a), 14(1) and 50(1) were not amended.
   - First fix: a dated note in the README and next to Article 4 in plain_english.md, until the clause could be redone (entry 13).
   - Lesson: checking the output against the source isn't enough. Check that the source is the version in force.

13. Run 5 (24 Dec 2026, gemini-3.5-flash): moved to the current law.
   Evidence: evidence/run5_output.md and evidence/run5_drafts_and_checks.md
   - The notebook now downloads the consolidated text of 27 July 2026. EUR-Lex wasn't loading that day, so it uses the EU Publications Office copy of the same text.
   - It compares each clause with the one in plain_english.md and only explains a clause again if the wording has changed. Three clauses were identical and kept their reviewed versions, including the hand correction in entry 11.
   - It stops with an error if a clause can't be found or doesn't contain the words expected.
   - Article 4 was explained again. The checker found no issues, and neither did Claude's line-by-line comparison with the law.
