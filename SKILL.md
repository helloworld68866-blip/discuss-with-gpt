---
name: discuss-with-gpt
description: Use when the user asks Codex to discuss an idea, plan, design, explanation, paper, prompt, or difficult judgment call with the logged-in ChatGPT website through the Codex in-app browser, or asks for a second opinion from web ChatGPT.
---

# Discuss With GPT

## Purpose

Use web ChatGPT as an outside discussion partner when a second model perspective could improve judgment, wording, strategy, or critique. This is for short, deliberate exchanges, not for delegating private workspace exploration or running a production bridge.

## Good Uses

- Stress-test a plan, research idea, architecture choice, or experimental design.
- Ask for alternative framings, missing objections, or clearer wording.
- Compare two explanations, abstracts, titles, prompts, or review comments.
- Get a second opinion on ambiguous tradeoffs after Codex has summarized the relevant context.
- Sanity-check public or user-approved material before Codex acts on it.

## Poor Uses

- Sending source files, secrets, credentials, private notes, raw datasets, screenshots, or long project context without explicit approval.
- Asking web ChatGPT to inspect the local repo directly; it cannot see Codex files unless Codex sends content.
- Replacing Codex's own verification, tests, or source-code reading.
- Long autonomous back-and-forth loops. Keep the exchange bounded.

## Discussion Packet

Before sending anything, reduce the issue to a compact packet:

1. Goal: what decision or improvement is needed.
2. Context: only the minimum user-approved facts.
3. Options: the competing choices or draft text, if any.
4. Ask: a precise request such as "find flaws", "suggest alternatives", or "rewrite more clearly".
5. Boundary: say what not to assume, and do not claim ChatGPT can access local files.

## Browser Workflow

1. Use the `browser:browser` skill.
2. Open `https://chatgpt.com/` in the Codex in-app browser.
3. Stop if login, MFA, CAPTCHA, or a security prompt blocks the page.
4. Start a new chat unless the user asked to continue the visible one.
5. Locate the visible ChatGPT composer from the current DOM snapshot; labels may be localized.
6. Send one discussion packet.
7. Wait for the visible reply, read it from the DOM snapshot, and report both the useful points and any caveats.
8. Include the conversation URL when useful.

## Safety Gate

If the message includes non-public or workspace-derived details, pause right before sending and ask the user to confirm the exact text and destination. For harmless test messages or user-provided public text, no extra confirmation is needed.

## Minimal Automation Hint

After the Browser skill initializes `tab`, prefer DOM snapshots and stable visible labels. A generic textbox locator can work only when the snapshot shows exactly one textbox:

```js
const input = tab.playwright.getByRole("textbox", {});
if (await input.count() !== 1) throw new Error("ChatGPT composer not uniquely found");
await input.fill(packet, { timeoutMs: 10000 });
await input.press("Enter", { timeoutMs: 10000 });
await tab.playwright.waitForTimeout(8000);
console.log("url=" + await tab.url());
console.log((await tab.playwright.domSnapshot()).slice(-8000));
```
