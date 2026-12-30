# LLM Token Counter and Inference Cost Calculator

Free, no-signup token estimator and LLM API cost calculator. Compare inference costs
across 18 Claude (Opus, Sonnet, Haiku), GPT-5.x and GPT-4o, and Gemini models - with
dated, sourced list prices. Plus a
context-window fit checker for your actual text.

**The price list is from August 27, 2026 and has not been updated since.** Newer models are
missing. On December 30, 2026, 11 of the 18 prices still matched the providers' own pages. The
other seven models (GPT-5, GPT-5 mini, GPT-5 nano, Gemini 3.7 Flash, Gemini 3.5 Flash,
Gemini 2.5 Pro and Gemini 2.5 Flash) were no longer listed there. Check the provider's page
before you rely on a figure.

**Use it here: [weioai.github.io/llm-cost-calculator](https://weioai.github.io/llm-cost-calculator/)**

## Features

- **Token estimator** - paste text, get an approximate token count (blended chars/4 +
  word-ratio heuristic). It is only an estimate, and it uses one formula for every model.
  Anthropic says Claude 4.7 and later make about 30 percent more tokens from the same text
  than its earlier models, so the count can run low for those.
- **Inference cost calculator** - input tokens, output tokens, requests/day in;
  cost per request / day / month out, for any model.
- **Comparison table** - the same workload priced across every model, sorted by
  monthly cost.
- **Context-window fit checker** - does your text fit the selected model's published
  context limit?

## Why trust the prices

Every price was a published list price, checked against the provider's official pricing
page, with the check date shown on the page (2026-08-27) and source links in
the footer of the tool. No invented numbers.

## Privacy

100 percent client-side. A single static HTML file with zero dependencies, no analytics,
no cookies, no network calls. Nothing you paste ever leaves your browser, and the page
works offline once loaded.

## Built by Weio

This calculator is one of our free developer utilities.

## License

MIT
