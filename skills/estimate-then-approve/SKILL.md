---
name: estimate-then-approve
description: Estimate the price of a requested SaleMate run and submit it within the credit ceiling.
---

# Estimate the cost of a run

Use `list_models` recommendation for a free capability and budget shortlist before the user chooses. Its base prices are indicative, and its budget is not spending permission. Estimate only the selected exact request; some estimates prepare and upload reference media, so do not call them merely to compare every candidate.

1. Call estimate_cost with the exact generation inputs and read get_account when the user needs their balance or connection limits.
2. State the price. Supply max_credits on every generation. A price above this ceiling is refused.
3. When the user has asked for the run and granted Create media permission, submit the exact inputs with max_credits. The connection covers runs of any price or frequency within the available balance and any daily cap.

Do not suggest circumventing limits with another connection. The one-active-Vanta rule applies to the user across all connections. ChatGPT replies must not contain top-up links or promotion text.
