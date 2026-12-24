# AI Law Explainer

My first Python project, built after finishing DeepLearning.AI's "AI Python for Beginners". It takes four articles of the EU AI Act, has an AI model explain each one in plain English without the legal jargon, then has the model check its own explanation against the law and fix it.

> **Correction, 24 December 2026:** the first version, published on 14 December, used the AI Act as first published in 2024. Article 4 (AI literacy) had been amended from 27 July 2026, so that explanation was out of date. The project now uses the current text, and Article 4 has been redone. The other three clauses weren't amended. What happened: [build log, entries 12 and 13](BUILD_LOG.md).

## How it works

The notebook runs four steps:

1. **Connects to an AI model.** Loads my Gemini API key from a private `.env` file (python-dotenv) and connects to Google's Gemini API (google-genai). It tries gemini-3.5-flash first and falls back to gemini-3.5-flash-lite if that isn't available.
2. **Downloads the law.** Fetches the current EU AI Act (the consolidated text of 27 July 2026) from the EU Publications Office, which runs EUR-Lex (requests). It turns the page into text (BeautifulSoup), finds the four clauses by their article headings and saves the original text to `clauses.txt`. The four clauses:
   - Article 4(1): AI literacy
   - Article 5(1)(a): the ban on manipulative AI
   - Article 14(1): human oversight
   - Article 50(1): telling people they are talking to an AI
3. **Makes two AI calls for each clause that has changed.** If a clause's wording is the same as last time, the version I already reviewed is kept. For a new or changed clause, the first call writes the plain-English version, explains up to 4 key terms and says what the clause leaves unclear. The second call checks that version against the clause (missing conditions or exceptions, a rule made narrower or broader, added information, blurred conditions) and writes a corrected final version. Temperature is set to 0 so answers vary less. If the free tier is busy or a reply comes back empty, it waits and retries, up to 3 times.
4. **Saves the results.** Writes the final version to `plain_english.md`, and each run's first drafts and checker findings to `evidence/`.

## Results

- It took four runs to get all four explanations to match the text I had downloaded. The output of every run is in `evidence/`.
  - Run 2: the Article 5 summary sounded right but was narrower than the law in two ways:
    - It said the AI "tricks people without them knowing". The law also bans deliberate manipulation or deception that people may notice.
    - It said people are pushed into "poor choices". The law says a decision they "would not have otherwise taken", which is not the same thing.
  - Run 4: the checking step caught three real errors in the first drafts.
- Human review: after four runs and an AI checking step, my own line-by-line read against the law still found one error. The explanation of "appreciably impairing" said "noticeably or seriously weakening", and "seriously" is stronger than the law. I removed it by hand. The unedited AI version is in `evidence/run4_output.md`.
- Run 5 (24 December 2026): moved to the current law. Only Article 4 had changed, so only Article 4 was explained again. The checker found nothing to fix, and neither did Claude's line-by-line comparison with the law.
- Trade-off: strict accuracy keeps Articles 5 and 50 close to the legal wording. They are correct but not very simple.

The full story, including what went wrong at each step: [How it was built and what went wrong](BUILD_LOG.md)

## How to run it

You need Python with Jupyter Notebook and a free Google Gemini API key from Google AI Studio.

1. Install the packages: `pip install google-genai python-dotenv requests beautifulsoup4`
2. In the project folder, create a file called `.env` containing one line: `GEMINI_API_KEY=your-key-here`
3. Open `explainer.ipynb` and run all cells. It takes 1 to 2 minutes.

Run as it is, it keeps the explanations already in `plain_english.md`, because the text it downloads is the same. The address in step 2 points to the version of 27 July 2026, so it needs updating if the Act is amended again. To have every clause explained again, set `REDO_ALL = True` in step 2. That gives you the AI's version without my hand correction, and the wording can differ slightly from run to run. Every run is saved separately in `evidence/`.

## Files

- `explainer.ipynb`: the notebook
- `plain_english.md`: the final output, checked against the law
- `clauses.txt`: the original text of the four clauses, as downloaded from the EU Publications Office
- `evidence/`: outputs from all five runs, with the prompts for the first two
- `BUILD_LOG.md`: every decision, problem and fix

## Built with

Python in Jupyter Notebook, the Google Gemini API (free tier), requests, BeautifulSoup and python-dotenv. I used Claude as a coding partner to write and test the code. I ran it, checked the output against the law and made the final correction.

## Source

EU AI Act, Regulation (EU) 2024/1689, [consolidated text of 27 July 2026](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng), downloaded from the EU Publications Office. © European Union.
