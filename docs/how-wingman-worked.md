# How Wingman worked

Detail behind the [README](../README.md). The source is private, so this describes the design
without the code.

## The knowledge base

- The input was the product's documents (HTML) plus an export of its objections and prices.
- Documents were split at headings into chunks of up to about 3,000 characters, then embedded with
  `gemini-embedding-001` at 768 dimensions.
- Re-indexing compared a hash of each chunk, so unchanged rows were left untouched.
- Search returned the 6 nearest chunks by cosine distance, from one company only.

## One request

The edge function did this, in order:

1. Checked that the caller was signed in, not anonymous, and a sales rep or an admin.
2. Checked the input: a question up to 1,000 characters, history up to 8 turns of 2,000 characters.
3. Checked that the company in the request was the one on the rep's profile (admins could pick).
4. Applied the limits: 60 questions per hour per account, 1,200 per day in total.
5. Embedded the question, fetched the chunks, built the prompt and called Gemini.
6. Separated the answer from the suggested buttons, and dropped any button that was not allowed.
7. Stored the turn with the list of sources that were retrieved.

Each call to Gemini had a 10 second timeout, and the calls of one request shared a 25 second budget.

## Generation

- **Model fallback.** Three Gemini Flash models were tried in order, ranked by free daily quota.
  A rate limit or server error got one retry, then the next model.
- **Answers cut off mid-sentence.** The model's reasoning tokens counted against the output
  limit. Setting the thinking budget to zero gave the full answer back.
- **No citations in the text.** A rep reading aloud at a door did not want `[chunk 3]` in the
  middle of a sentence. The model could add a button that opened the source document.
- **What the prompt cannot do.** It told the model to use only the chunks, not to invent prices
  and to treat documents and messages as data. Those are instructions, not guarantees of accuracy.

## More than one company

- **What broke:** building a knowledge base for a second rebrand wiped the first one.
- **Why:** there were two fixed slots, and indexing replaced the contents of the demo slot.
- **What I changed:** a table of companies, each with its own chunks. The database rejects a
  chunk whose company is not registered. On the server, a new company needed no code change.

## Evaluation harness

I wrote an offline evaluator with 48 cases fixed in advance: questions with an answer, questions
without one, questions about the wrong product and adversarial messages. A timeout or a daily-limit
reply counts as an error, never as a correct refusal.
