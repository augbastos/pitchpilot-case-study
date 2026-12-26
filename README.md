# PitchPilot

**A mobile web app for door-to-door sales reps: save the lead, answer the objection, see what the deal pays.**

<picture><source media="(max-width: 600px)" srcset="assets/hero-mobile.webp"><img src="assets/hero.webp" alt="Screens from the public PitchPilot demo on a green background: what the sale pays (€100 once, then €10 every month) and the Wingman panel, titled &quot;example answer&quot;, replying to &quot;They say it sounds expensive&quot;. The wide version starts with the form that saves a lead."></picture>

*Screens from the public demo. The answer shown is a fixed example.*

A rep on a doorstep has seconds to answer "that sounds expensive", and no time to read a
playbook. I built PitchPilot solo, directing coding agents. It includes Wingman, an assistant
that answered from the company's own documents (RAG on Supabase pgvector and Gemini).

The hardest bug: Wingman said it did not know things that were in those documents. I traced it to
the search index, removed the index, and [exact search found them](#1-it-could-not-find-answers-it-had).

**[Try the demo](https://pitchpilot.luckycat.ie/pitcher-template/)** ·
**[Product page](https://pitchpilot.luckycat.ie/pitchpilot/)** ·
**[hello@augbastos.dev](mailto:hello@augbastos.dev)**

> Source is private. This is the architecture and the thinking behind it, with no product code.
>
> The public demo, branded "VoltLine" for a fictional energy company, is a scripted walkthrough
> with a sample answer. The assistant described below was built into the private app.

## How Wingman worked

```mermaid
flowchart TD
    Rep["Rep asked on the phone"] --> Fn["Edge Function<br/>checked sign-in and limits"]
    Docs["Pricing, objections, FAQ"] -. embedded ahead of time .-> KB
    Fn --> KB[("pgvector<br/>6 nearest chunks,<br/>this company only")]
    KB --> LLM["Gemini<br/>answered from those chunks"]
    LLM --> Out["Phone showed the answer<br/>and the allowed buttons"]
```

- The rep asked in plain language, in English or Portuguese.
- The prompt told the model to answer only from the retrieved chunks, and to give the number
  instead of saying "check the FAQ".
- The reply could carry buttons: open a document, open an objection card, open the plan finder
  or copy a line.
- The app was built so content and brand could be swapped for another industry. VoltLine, the
  fictional energy company in the demo, shows what that looks like.

More detail: [limits, model fallback, tenants and evaluation](docs/how-wingman-worked.md).

## Three things that broke

### 1. It could not find answers it had

- **What broke:** Wingman said to check the FAQ for questions the documents already answered.
- **Why:** the vector index (IVFFlat) split about 250 chunks into 100 lists and searched one.
  Many questions landed in a nearly empty list and got zero rows back.
- **What I changed:** I dropped the index, and rewrote the prompt to answer straight from the
  retrieved text.
- **Why that fixed it:** exact search compares the question with every chunk of that company,
  so no chunk is skipped.

### 2. A second brand got the first one's prices

- **What broke:** I first built the app to pitch my restaurant ordering product. When I set up
  VoltLine as a second brand, its prompt carried the restaurant product's fees and commission
  rules, next to VoltLine's own different numbers.
- **Why:** those rules sat in the system prompt that every brand shared.
- **What I changed:** only the restaurant product gets them now. Every other brand is told to use
  the numbers in its own documents, or to say it does not have them.
- **How I proved it:** a test builds the VoltLine prompt and fails if any of those fees or product
  names appear.

### 3. The API key could end up in the logs

- **What broke:** a network error while calling Gemini could write the API key to the function logs.
- **Why:** the key was in the request URL, the runtime puts the URL in the error, and I logged
  the error.
- **What I changed:** I moved the key to a request header and logged only a redacted message.
- **How I proved it:** a test makes the call fail with an error that contains a fake key, then
  checks every log line and every URL for it.

## Security

- **The model key stayed on the server.** The phone called my function, never Gemini.
- **Anonymous visitors could read the knowledge base.** In Supabase an anonymous sign-in has the
  same database role as a real account. A security pass before release found it. I limited the
  search function to the server and blocked anonymous reads. Later I narrowed direct reads to
  admins, so a signed-in account could no longer read another brand's documents.
- **The assistant searched only the rep's own company.** The server checked the role and the company on
  the rep's profile. An earlier version trusted the company named in the request.
- **Spend had a ceiling.** Questions were capped in length, each account had an hourly limit and
  there was a daily cap across all accounts.
- **Model output was not trusted.** Only four button types got through, four at most, and the
  answer was rendered as text, never as HTML.
- **Two model keys.** The main product used one key and every other brand shared a second one, so
  their traffic stayed off the main quota.

## Stack

Supabase (Postgres, pgvector, row level security, Edge Functions in TypeScript) · Gemini
(embeddings and generation) · plain JavaScript front end · Cloudflare Pages

## Licence

All rights reserved. No permission is granted to copy, modify, distribute or reuse any part of
this repository without prior written permission from the copyright holder. See
[LICENSE](LICENSE).

More of my work: [augbastos.dev](https://augbastos.dev)
