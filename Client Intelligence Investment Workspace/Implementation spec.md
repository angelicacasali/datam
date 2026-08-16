# Client Intelligence Workspace — build spec

Prototype: `Client Intelligence Workspace.dc.html` (open in a browser; `support.js` must sit beside it).
Everything below describes the prototype's intended behaviour, not aspirations beyond it.

---

## 1. Scope

One client, one proposal draft. Three screens behind a header nav:

| Screen | Purpose |
|---|---|
| Build proposal | Client intelligence rail + catalog + proposal draft tray |
| Strategy research | Desk notes on the advisor's preferred strategies, comparison, and a bridge back into the draft |
| Implementation | Current accounts and positions, and the overlap with what the proposal keeps |

Deliberate non-goals: no similarity scoring, no generated recommendations, no clustering, no per-product usage statistics. Every number shown is either entered by the advisor or read from a record the firm already holds.

---

## 2. Build proposal

### 2.1 Client intelligence rail (left, fixed width)
Three sections, newest first within each: **Pitch**, **Soft signals**, **Conflicts**.

- Each item: title, one-line detail, and its source in monospace (call note, email, account event, policy reference).
- Clicking an item toggles it as a **lens**. Lenses re-rank the catalog and dim non-matching rows; they never hide rows.
- Conflicts carry a type label: profile vs. behaviour, proprietary, held away.

**Acceptance**
- AC1 Every intelligence item displays a source string. An item without a source does not render.
- AC2 Clicking an item toggles its lens; the item shows the active state; the catalog re-sorts.
- AC3 "Clear all filters" clears lenses, the catalog search box, and product filter chips in one action.
- AC4 No lens is active on first load.

### 2.2 Ownership groups (top of the centre column)
Three cards: Taxable, Tax-deferred, Tax-free. Each shows accounts in the group, allocated %, a bar with a hatched remainder, and a status sentence.

- Allocated % = sum of the weights of draft lines whose group is that card.
- Target per group is firm/plan data (55 / 35 / 10 in the prototype).
- Status wording: `Fully allocated` · `N% of its T% target still to allocate` · `Nothing allocated of its T% target` · `N% over its T% target`.
- Clicking a card makes it the current group; the draft tray scopes to it.

**Acceptance**
- AC5 Incompleteness is stated in words, not implied by a short bar.
- AC6 The group cards, the header total and the tray chip never disagree.
- AC7 A group is complete only when its lines sum exactly to its target.

### 2.3 Catalog (centre)
Tabs: **Strategies · Funds · Securities · Building blocks · Favorites · By risk profile**.

- Filter row is contextual: strategy filters (risk class, objective) on Strategies; product filters on the rest.
- Product filters in the prototype: objective (income, growth, capital preservation, defined outcome), wrapper (ETF, mutual fund, SMA, structured note, annuity), source (in-house, external), risk band (1–3, 4–6, 7–10), fee under 0.25%.
- Counter reads `no filters` / `1 filter applied` / `N filters applied`.
- Every row has a star (advisor favourite) and an **Add**, which adds to the **current group**.
- Add never reads "Added". The same instrument can sit in more than one group; a draft line is keyed by instrument + group.
- Securities tab is search-first, with "add a security by ticker or CUSIP" for anything the catalog does not carry.

**Acceptance**
- AC8 Adding the same instrument to two different groups produces two independent lines with independent weights.
- AC9 Removing a line removes only that instrument-and-group pair.
- AC10 Filter chips narrow the list and the counter agrees with the number of active chips.

### 2.4 Proposal draft tray (bottom of the centre column)
Scoped to the current group. Columns: Holding (with its group beneath), Weight %, Value, remove.

- Weight is the only editable field. Value = weight ÷ 100 × total investable, recomputed on every keystroke.
- Header: group name, step ("group 1 of 3"), open-items chip, **Make it 100%**, **Save as block**, and the wayfinding button.
- **Make it 100%** scales each group's lines to that group's target. A group with no holdings cannot be filled; the button's tooltip says which group is empty and why the draft is still short.
- Wayfinding button names the next incomplete group and its remaining percentage; when all three are complete it reads **Continue to implementation**. Never shows a negative percentage.

**Acceptance**
- AC11 The Value column always follows the weight just typed.
- AC12 The wayfinding button always names a real next action.
- AC13 Blank weight is reported as an open state, not as compliant.

### 2.5 Chat rail (right, ~22%)
Read-only. Answers quote the client file with a source line. It does not propose holdings. Any counts it states are derived from the current draft, never hardcoded.

---

## 3. Strategy research

- Left column loads the advisor's **preferred strategies** and says so ("Your N preferred strategies are loaded").
- A search box searches all strategies; results can be starred into the preferred set.
- Tick one strategy → desk note: what it is, four figures (yield, fee, volatility, worst year), what it holds, where it fits and where it does not.
- Tick several → comparison table across the same measures.
- **Bridge back to the draft**: in both views, buttons put the selection into a named ownership group and return to Build proposal with that group current. In comparison, all ticked strategies can be applied at once, or one at a time.
- If the target group already has holdings, an interstitial states what will be lost and offers **Replace what is there** / **Add alongside** / **Cancel**.

**Acceptance**
- AC14 Applying a strategy to a non-empty group always requires an explicit replace-or-add choice, naming the tickers that would be removed.
- AC15 Replace also clears the weights of the lines it removes.
- AC16 After applying, the user lands on Build proposal with the target group current.
- AC17 Figures are labelled as the desk's trailing numbers, not a projection for this client.

---

## 4. Implementation

Reachable only when all three groups are complete. Until then the tab is inert and the header states "Implementation opens once every group reaches its target."

- Current accounts, each with its ownership group, value, and positions (ticker, name, value, weight, unrealised gain, action).
- Action per position: Keep · Trim to N% · Sell · Hold pending discussion, colour-coded.
- Right panel: overlap with the proposal (aligned, to be sold or trimmed, held away, turnover) and the **Keeps** list with a reason per keep.

**Acceptance**
- AC18 The screen cannot be opened with any group short of its target.
- AC19 Every position carries exactly one action.
- AC20 Every keep carries a reason.

---

## 5. Data the build needs

Already in your systems (assumed):
1. Client profile — age, life phase, risk classification.
2. Client intelligence records — call notes, emails with attachments, account events, each with a source reference and timestamp.
3. Conflict rules — policy references (e.g. proprietary product policy), held-away aggregation.
4. Product catalog — proprietary products, funds, individual securities, with wrapper, objective, risk band, yield, fee, in-house flag.
5. Accounts with tax treatment (this is what makes ownership groups a rollup rather than a new object) and current positions with cost basis.
6. Advisor favourites and standing preferences.
7. Saved building blocks and the advisor's own strategy notes, each tied to a risk classification.

Needs a decision from you:
- Should risk classes be the three shown, or the firm's own scale?
- Are strategy notes free text per advisor, or a short firm-curated list?
- Does the proposal state have an action layer chat could write into, or does chat stay read-only for v1?
- Is the group target set (55/35/10) per household, per plan, or firm default?

---

## 6. Suggested build order

1. Ownership groups and the draft tray. Rollup plus layout on data you already hold; no new tables.
2. Client intelligence rail with lenses. Needs the source reference on every record.
3. Catalog tabs and filters. Only ship the filters your product data can actually support.
4. Strategy research and the bridge into the draft.
5. Implementation screen.
6. Chat actions, only if an action layer already exists.
