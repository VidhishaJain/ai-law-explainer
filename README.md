# AI Law Explainer

My first Python project, built after finishing DeepLearning.AI's "AI Python for Beginners". It takes four articles of the EU AI Act, has an AI model explain each one in plain English without the legal jargon, then has the model check its own explanation against the law and fix it.

> **Update, 24 December 2026:** this version uses the AI Act as first published in 2024. An amendment, Regulation (EU) 2026/1744, changed Article 4 (AI literacy) from 27 July 2026, so the Article 4 explanation here describes the old rule. Companies used to have to take measures to *ensure*, to their best extent, a sufficient level of AI literacy. They now have to take measures to *support its development*, without guaranteeing any specific level. The other three clauses, 5(1)(a), 14(1) and 50(1), were not amended. Current text: [EUR-Lex, consolidated version of 27 July 2026](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng).

## How it works

The notebook runs four steps:

1. **Connects to an AI model.** Loads my Gemini API key from a private `.env` file (python-dotenv) and connects to Google's Gemini API (google-genai). It tries gemini-3.5-flash first and falls back to gemini-3.5-flash-lite if that isn't available.
2. **Downloads the law.** Fetches the official EU AI Act page from EUR-Lex (requests), finds the four clauses by their IDs in the page's HTML (BeautifulSoup) and saves the original text to `clauses.txt`. The four clauses:
   - Article 4: AI literacy
   - Article 5(1)(a): the ban on manipulative AI
   - Article 14(1): human oversight
   - Article 50(1): telling people they are talking to an AI
3. **Makes two AI calls per clause.** The first writes the plain-English version, explains up to 4 key terms and says what the clause leaves unclear. The second checks that version against the clause (missing conditions or exceptions, a rule made narrower or broader, added information, blurred conditions) and writes a corrected final version. Temperature is set to 0 so answers vary less. If the free tier is busy or a reply comes back empty, it waits and retries, up to 3 times.
4. **Saves the results.** Writes the final version to `plain_english.md`, and the first drafts and checker findings to `evidence/`.

## Results

- It took four runs to get all four articles accurate. The output of every run is in `evidence/`.
  - Run 2: the Article 5 summary sounded right but was narrower than the law in two ways:
    - It said the AI "tricks people without them knowing". The law also bans deliberate manipulation or deception that people may notice.
    - It said people are pushed into "poor choices". The law says a decision they "would not have otherwise taken", which is not the same thing.
  - Run 4: the checking step caught three real errors in the first drafts.
- Human review: after four runs and an AI checking step, my own line-by-line read against the law still found one error. The explanation of "appreciably impairing" said "noticeably or seriously weakening", and "seriously" is stronger than the law. I removed it by hand. The unedited AI version is in `evidence/run4_output.md`.
- Trade-off: strict accuracy keeps Articles 5 and 50 close to the legal wording. They are correct but not very simple.

The full story, including what went wrong at each step: [How it was built and what went wrong](BUILD_LOG.md)

## How to run it

You need Python with Jupyter Notebook and a free Google Gemini API key from Google AI Studio.

1. Install the packages: `pip install google-genai python-dotenv requests beautifulsoup4`
2. In the project folder, create a file called `.env` containing one line: `GEMINI_API_KEY=your-key-here`
3. Open `explainer.ipynb` and run all cells. It takes 1 to 2 minutes.

Running it overwrites `plain_english.md` and the run 4 files in `evidence/` with a fresh AI version, without my hand correction. The wording can also differ slightly from run to run.

## Files

- `explainer.ipynb`: the notebook
- `plain_english.md`: the final output, checked by me against the law
- `clauses.txt`: the original text of the four clauses, as downloaded from EUR-Lex
- `evidence/`: prompts and outputs from all four runs
- `BUILD_LOG.md`: every decision, problem and fix

## Built with

Python in Jupyter Notebook, the Google Gemini API (free tier), requests, BeautifulSoup and python-dotenv. I used Claude as a coding partner to write and test the code. I ran it, checked the output against the law and made the final correction.

## Source

EU AI Act, Regulation (EU) 2024/1689, text as published in the Official Journal in 2024, from EUR-Lex (https://eur-lex.europa.eu). © European Union.
