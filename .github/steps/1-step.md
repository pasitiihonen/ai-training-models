> **Note:** AI model versions change frequently. The models referenced in this exercise may have been updated or replaced. Before starting, check [Models Overview](https://platform.claude.com/docs/en/about-claude/models/overview) or the [Model configuration](https://code.claude.com/docs/en/model-config) for the currently available models and choose one smaller and one larger model for the comparison.

### Does Model Choice Affect Cost?

In this exercise you will implement the same refactoring task twice — once with a smaller model and once with a larger model — and compare how many tokens each approach consumed. This gives you hands-on evidence of how model selection affects cost when using AI coding assistants.

---

<!-- github-only -->
## Setup — clone your copy

Clone your copy of this repository (the one created from the template) to your computer and open it in a terminal:

```
git clone <URL of your copy>
cd <name of your repo>
```

You can copy the URL from the green **Code** button on your repository page.
<!-- /github-only -->
<!-- mcp-only
## Setup

Claude has already written the starter files into this folder. Open a terminal here.
-->

---

## Before You Start: Choose Your Refactoring Plan

You have two options:

**Option A — Use the provided plan (recommended if short on time)**
A ready-made plan is available at `docs/RefactoringPlan.md`. Use this to get straight to the comparison.

**Option B — Write your own plan (~10 minutes, requires more tokens)**
If you have extra time and want the full experience, ask Claude to analyse the `app1` codebase and produce a `refactorPlan.md` before starting. This mirrors a real-world planning workflow but will consume additional tokens.

---

## Exercise

### Part 1 — Implement with Sonnet

1. Open a terminal and start Claude Code:
   ```
   claude
   ```

2. Confirm you are using the **Sonnet** model. Type:
   ```
   /model
   ```
   If the model shown is not `claude-sonnet`, switch to it using `/model` and selecting Sonnet.

3. Prompt Claude to implement the refactoring plan on the `app1` folder, install dependencies, and run the tests. Example prompt:
   ```
   Read docs/RefactoringPlan.md and implement all phases on the app1 folder.
   After making the changes, run npm install and npm test inside app1.
   ```

4. Once Claude finishes, check your token usage:
   ```
   /context
   ```
   Then ask Claude to save the output to a file for later comparison:
   ```
   Write the output of /context to docs/tokens-sonnet.md
   ```
   **Note the total tokens used.** You will need this for Part 3.

   > **What `/context` actually shows:** a point-in-time snapshot of the current context
   > window (mostly input tokens) at the moment you ran it — not a record of what was
   > actually billed. It's a useful proxy for "how much context this run built up," but on
   > its own it's missing several things a real invoice includes. Part 3 walks through why
   > that matters and how to account for it.

---

### Part 2 — Implement with Opus

5. Start a **fresh Claude session** so the context from Part 1 does not carry over. Either:
   - Type `/clear` in the current session, or
   - Open a new terminal and run `claude` again.

6. Confirm or switch to the **Opus** model:
   ```
   /model
   ```
   Select `claude-opus` if it is not already active.

7. Prompt Claude to implement the same refactoring plan on the `app2` folder, install dependencies, and run the tests:
   ```
   Read docs/RefactoringPlan.md and implement all phases on the app2 folder.
   After making the changes, run npm install and npm test inside app2.
   ```

8. Once Claude finishes, check your token usage again and save the output:
   ```
   /context
   ```
   Then ask Claude to save the output to a file:
   ```
   Write the output of /context to docs/tokens-opus.md
   ```
   Same caveat as Part 1: this is a snapshot of context size, not a bill.

---

### Part 3 — Compare and Reflect

Compare the token counts from Part 1 and Part 2:

- Which model used more tokens to complete the same task?
- Did both models produce passing tests?
- Given the token difference, when would you choose the smaller model vs. the larger one?

**Why the raw numbers in `docs/tokens-*.md` aren't the actual bill.** A real invoice depends
on more than the input-token count `/context` shows you:

- **Output tokens are billed separately, at roughly 5× the input rate.** The snapshot files
  don't include them at all.
- **Billing is cumulative across every turn in the session**, not just the final context
  size. A session that took more back-and-forth to reach the same result costs more than
  the last snapshot alone suggests.
- **Cache reads/writes can materially affect the real input cost.** Cache reads are typically discounted and cache writes are priced separately; repeated file contents and instructions may be cached, but `/context` doesn't break these components out.
- **Sonnet and Opus use different tokenizers** — the same text produces different token
  counts on each (roughly 30% variance), so comparing the two `/context` numbers directly
  is comparing different units, not just different quantities.

Because of this, treat the numbers in `docs/tokens-sonnet.md` and `docs/tokens-opus.md` as a
**proxy for context size, not a substitute for an actual bill.**

9. Ask Claude to reason about the *real* cost difference between the two runs, not just the
   raw snapshot numbers. Use the token counts from `docs/tokens-sonnet.md` and
   `docs/tokens-opus.md` as a starting point, current API pricing at
   **https://claude.com/pricing#api**, and have Claude account for the factors above:
   ```
   I ran the same refactoring task with two models. The token usage snapshots are in
   docs/tokens-sonnet.md and docs/tokens-opus.md.

   These are point-in-time /context snapshots, not actual billing data — they're missing
   output tokens (billed at ~5x the input rate), don't reflect cumulative input across every
   turn in the session, and don't break out cache reads/writes. Sonnet and Opus also use
   different tokenizers, so the raw counts aren't directly comparable unit-for-unit.

   Using the pricing at https://claude.com/pricing#api, estimate the real cost for each run
   as best you can from the information available, explicitly call out which of the factors
   above you had to approximate or couldn't account for, and summarise the difference between
   the two models — including how much of the gap you're confident in versus how much is
   estimation error.
   ```

   The point of this exercise isn't to produce a precise dollar figure — with only the
   `/context` snapshots available, you can't. It's to see *why* raw token counts overstate
   your confidence in a cost comparison, and to practice reasoning about the factors that
   actually drive an LLM API bill.

---

### Part 4 — Optional: Ask Claude to Compare the Two Implementations

In either Claude session, ask Claude to diff the two refactored folders and summarise the differences:

```
Compare the app1 and app2 folders. Focus on the source files under src/.
Summarise what is different between the two implementations — are the differences
structural/architectural, or mostly cosmetic (naming, formatting, style)?
```

You should find that both models made the same meaningful changes (constants extracted, type assertions removed, console calls gated, etc.) and that any differences between `app1` and `app2` are superficial — things like variable naming choices, comment wording, or minor formatting. The architecture and public API are identical in both.

This is the key takeaway: **the smaller, cheaper Sonnet model produced a refactor that is functionally equivalent to the one from the larger Opus model**, at meaningfully lower cost per token billed. For well-defined, scoped tasks like this, the smaller model is often the right choice.

---

<!-- github-only -->
### Automated Checks

The CI pipeline will verify:

1. Tests pass in both `app1` and `app2`
2. Dependencies updated in both `app1/package.json` and `app2/package.json`
3. Two `tokens-*.md` files exist in the `docs/` folder

**Note:** Make sure to commit any changes Claude makes to `app1` and `app2` so the CI pipeline can pick them up.

<details>
<summary>Having trouble? 🤷</summary><br/>

 * If Claude is not switching models, try typing `/model` and selecting from the list interactively.
 * If `npm test` fails, share the error output with Claude and ask it to fix the issue before moving on.
 * If `/context` does not show a token count, try `/status` or check the session summary at the top of your Claude session.
 * If nothing happens for a while after committing your code, or if the tests don't pass, check the [Actions](../actions) tab to see what went wrong.
 * If you are still having trouble, ask for help in the course support channel.

</details>

---

<img alt="Amin 2.0" src="../images/amin2_smile.png" align="right" height="125px" />

Please, follow the steps above.
I'll watch your progress in the background to provide feedback. 🧐
<!-- /github-only -->
<!-- mcp-only
When you are done, ask me to check your solution.
-->
