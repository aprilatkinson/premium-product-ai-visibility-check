# AI Visibility Check

**Can AI explain why your product is worth the price?**

A free skill for Claude (it also works with other assistants) that checks whether a product page gives AI shopping assistants enough facts to answer the questions shoppers actually ask:

- *Is it worth the money?*
- *Why is it more expensive than the cheaper option?*
- *Who should not buy it?*

Shoppers increasingly ask AI assistants to summarise reviews, judge a price and suggest something cheaper. When a product page offers only adjectives ("premium", "advanced formula", "high quality"), assistants have nothing specific to quote, and a premium product gets the same generic summary as everything else.

Made by [Bifrost Labs](https://bifrostlabs.ai), based on *The AI-Ready Product Content Playbook*.

---

## What it does

Give it a product page (URL or pasted text), the price and the cheaper alternative shoppers compare it with. It returns a short report:

| Section | What you get |
|---|---|
| **Verdict** | One sentence on what an assistant can and can't say from your page |
| **Five-rules scorecard** | A 0–2 score per rule, with quotes from your page as evidence |
| **Page-only answers** | The best answers your own content supports for the three shopper questions, rated Specific, Generic or Missing |
| **Top 3 fixes** | The exact text to change, and the fact or proof you need |
| **Before / after** | One rewritten claim, using only your facts |
| **Claims to review** | Health, environmental and other regulated claims to check with your legal or regulatory team |
| **Retest plan** | Ready-to-copy prompts and a log template to test ChatGPT, Gemini, Perplexity and Claude over time |

It also offers a 10-point self-assessment that looks beyond one page: fact sheet, channels, reviews, translations and AI baselines.

## The five rules it checks

1. **Facts beat adjectives.** Assistants can compare facts, not adjectives.
2. **Keep claim and evidence together.** Assistants lift single sentences, so a claim needs its proof in the same line.
3. **Say it the same way everywhere.** Conflicting specs across site, Amazon and retailers make assistants say less, or repeat the wrong version.
4. **Answer the real questions.** If your page doesn't answer "is it worth it?", the assistant quotes a forum or a competitor.
5. **Put proof next to the product.** Proof on a separate page or in a PDF often isn't connected to the product.

## Built-in safeguards

- **Never invents facts.** Missing information is marked `[NOT ON THE PAGE]` or `[EVIDENCE NEEDED]`.
- **Quotes your page** as evidence for every finding.
- **Never makes up what other assistants say.** It only analyses answers you paste in, or its own answers, clearly labelled.
- **Flags regulated claims** for your legal or regulatory team instead of judging them.
- **No promises** of rankings, mentions or sales.

---

## Install

### Claude (claude.ai or the desktop app)

1. Download this repository as a ZIP (**Code → Download ZIP**) and unzip it.
2. Zip the inner `ai-visibility-check` folder on its own (the folder that contains `SKILL.md`).
3. In Claude's settings, find **Skills** and upload that ZIP. Skills need to be available on your plan.

### Claude Code

```bash
git clone https://github.com/aprilatkinson/premium-product-ai-visibility-check.git
cp -r premium-product-ai-visibility-check/ai-visibility-check ~/.claude/skills/
```

### ChatGPT, Copilot or other assistants

Create a custom assistant (for example a custom GPT). Paste the contents of `SKILL.md` into its instructions and upload the files in `references/` as knowledge files. Or paste `SKILL.md` into a chat and then give it your product page.

## Use it

Try prompts like:

> Run an AI visibility check on this product page: [URL]. It costs €68; shoppers compare it with €10 niacinamide serums.

> Check this Amazon listing and our product page for AI visibility. Are they consistent? [paste both]

> Here are the answers ChatGPT and Perplexity gave to "Is [product] worth the money?". What do they tell us about our page?

### Good to know

- **Some shop pages block automated reading,** including many retailer and marketplace pages. If the assistant can't read the URL, paste the page text in: title, highlights, description, technical details and FAQ. Pasting also gives the most exact audit, because every quote comes straight from your text.
- **Check more than one version.** Paste your brand page and your Amazon or retailer listing together to get the consistency check (rule 3).
- **Price matters.** If your page doesn't show the price, tell the assistant what it is. It will also flag the missing price as a finding.

---

## What's in this repository

```
ai-visibility-check/
├── SKILL.md                      Instructions for the assistant
└── references/
    ├── five-rules.md             The five rules with scoring guidance
    ├── self-assessment.md        10-point self-assessment
    ├── assistant-test-log.md     Three-question test prompts and log template
    └── report-template.md        Report structure
```

## Want the full method?

This skill diagnoses the problem. **[The AI-Ready Product Content Playbook](https://bifrostlabs.ai/digital-products/)** (155 pages) shows how to fix it: master fact sheets and claim maps, price-story ladders, product page, FAQ, Amazon and retailer templates, 10 AI test prompts, worked examples across 12 categories, and EU claims guidance.

Read the free article: [AI visibility for premium and luxury consumer products](https://bifrostlabs.ai/insights/ai-visibility-premium-products/).

## Requirements and limitations

- Requires an AI assistant that can follow custom instructions. Skills support depends on your Claude plan and settings.
- Reading URLs requires web access in your assistant. Many retailer and marketplace sites block automated access, and some pages only load their text in a browser. If a page can't be read, paste its text instead.
- AI tools change often. Results may differ between assistants, versions and settings.
- Provided free and "as is", without warranty or support obligations (see LICENSE).

## Disclaimer

This skill provides general educational guidance about product content. It is not legal or regulatory advice. AI assistants change often, and no result in AI answers, search, traffic or sales is guaranteed. Have regulated claims reviewed by qualified people before publishing.

## License

MIT. Free to use, adapt and share, with the copyright notice kept. See [LICENSE](LICENSE).

© 2026 April Atkinson, Bifrost Labs · [bifrostlabs.ai](https://bifrostlabs.ai)
